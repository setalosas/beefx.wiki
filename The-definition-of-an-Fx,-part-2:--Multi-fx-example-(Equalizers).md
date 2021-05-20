Of course it's possible to define more than one Fx in a module. (Or split it into multiple ones.) What defines an Fx is the call to registerFxType call no matter of the structure of the modules.

A typical case for effect definition when we want to register different versions of the same effect with small differences between them. Sometimes this differentiation can be done with the state properties, sometimes it is easier to make separate Fxs. For example we have 4-, 6-, 10-band or British equalizers, in this case we will define them as stand-alone components for the user interface although we want to manage them in one place in the code.

![](https://github.com/setalosas/beefx/blob/main/doc/eq.png)

In order to do this we can use factory-factoring functions (almost High Order Components). Let's see the source for the equalizers (it's quite concise regarding that we have four different components with graphs here):

```JavaScript
onWaapiReady.then(waCtx => {
  const {registerFxType, connectArr} = BeeFX(waCtx)

  const createEqualizer = ({name, variant, bands}) => { //8#482 ---- equalizer type factory ----
    const gain = {defVal: 0, min: -24, max: 24, arrayIx: [0, bands - 1], unit: 'dB'}
    const preset = {defVal: eqPresetNames[0][1], type: 'strings', subType: eqPresetNames}
    const detune = {defVal: 0, min: -1200, max: 1200, arrayIx: [0, bands - 1], unit: 'cent', color: 120}
    const Q = {defVal: 1, min: .01, max: 100, arrayIx: [0, bands - 1], subType: 'exp'}
    
    const eqFx = {
      def: {
        ...(variant === 'classic' ? {preset, gain} : {gain, detune, Q}),
        multiGraph: {type: 'graph'}
      },
      midi: {arrays: variant === 'classic' ? 'gain' : 'gain,detune,Q'},
      name,
      graphs: {
        multiGraph: getIncArray(0, bands - 1).map(ix => ({
          graphType: 'freq',
          filter: 'bandNode' + ix, // fx => fx.int.bandNodes[ix]
          minDb: -26,
          maxDb: 28,
          diynamic: .8,
          renderSet: {doClear: ix === 0, doGrid: ix === 0, doGraph: true},
          phaseCurveColor: `hsla(${getHsp(ix / bands, 99, 75)}, .5)`,
          magCurveColor: `hsl(${getHsp(ix / bands, 90, 55)})`
        }))
      }
    }

    eqFx.setArrayValue = (fx, key, [ix, value], {int} = fx) => ({
      gain: _ => fx.setAt(int.bandNodes[ix], 'gain', value),
      detune: _ => fx.setAt(int.bandNodes[ix], 'detune', value),
      Q: _ => int.bandNodes[ix].Q.value = value
    }[key])

    eqFx.setValue = (fx, key, value, {int} = fx) => ({
      preset: nop //: NYI
    }[key])
            
    const bandTable = {
      british4: {Q: 1, freqs: [80, 640, 2560, 8192]}, // 5120
      classic4: {Q: .5, freqs: [30, 240, 1920, 15360]},
      classic6: {Q: 1.2, freqs: [20, 80, 320, 1280, 5120, 15360]},
      classic10: {Q: 2.5, freqs: [31, 63, 125, 250, 500, 1000, 2000, 4000, 8000, 16000]}
    }

    eqFx.construct = (fx, pars, {int} = fx) => {
      int.bandNodes = []
      for (let i = 0; i < bands; i++) {
        const bandNode = waCtx.createBiquadFilter()
        bandNode.frequency.value = bandTable[variant + bands].freqs[i] 
        bandNode.type = 'peaking'
        bandNode.Q.value = bandTable[variant + bands].Q
        int['bandNode' + i] = int.bandNodes[i] = bandNode
      }
      connectArr(fx.start, ...int.bandNodes, fx.output)
    }
    return eqFx
  }
  registerFxType('fx_eq4', createEqualizer({name: 'Equalizer (classic 4-band)', variant: 'classic', bands: 4}))
  registerFxType('fx_eq6', createEqualizer({name: 'Equalizer (classic 6-band)', variant: 'classic', bands: 6}))
  registerFxType('fx_eq10', createEqualizer({name: 'Equalizer (classic 10-band)', variant: 'classic', bands: 10}))
  registerFxType('fx_eqb4', createEqualizer({name: 'Equalizer (British 4-band)', variant: 'british', bands: 4}))
})
```

The last four lines are the key: we call registerFxType four times with four names, but we pass each time a bit different Fx class returned by the `createEqualizer` function.

### The definition object

We populate the definition object according the variant parameter we got in the `createEqualizer` function. That means we will have different band counts and also different parameters for the British one:

```JavaScript
 const createEqualizer = ({name, variant, bands}) => { //8#482 ---- equalizer type factory ----
    const gain = {defVal: 0, min: -24, max: 24, arrayIx: [0, bands - 1], unit: 'dB'}
    const preset = {defVal: eqPresetNames[0][1], type: 'strings', subType: eqPresetNames}
    const detune = {defVal: 0, min: -1200, max: 1200, arrayIx: [0, bands - 1], unit: 'cent', color: 120}
    const Q = {defVal: 1, min: .01, max: 100, arrayIx: [0, bands - 1], subType: 'exp'}
    
    const eqFx = {
      def: {
        ...(variant === 'classic' ? {preset, gain} : {gain, detune, Q}),
        multiGraph: {type: 'graph'}
      },
      midi: {arrays: variant === 'classic' ? 'gain' : 'gain,detune,Q'},
      name,
      graphs: {
        ...
      }
    }
```
Note that we have special state property types here: arrays.

### State property arrays

There are many cases when an effect or filter has an array of parameters. Coefficients for IIR filters, cosine & sine terms for wavetable or as in our case: frequencies for an equalizer. As we don't want to define a property for each element for the array, we use a shortcut: the `arrayIx: [0, n]` property in the state. 

Note: under the hood there _will_ be state props called gain[0] etc. created. Lets have a look at the def object in DevTools:

![](https://github.com/setalosas/beefx/blob/main/doc/defeq.png)

There are properties here that we definitely didn't define. However, when we register our Fx, BeeFX compiles or transforms it, and at this point - among other things - it will generate a stand-alone property for each array item. Also it adds a `skipUi: true` prop to the original array def state properties, so they won't be displayed on the ui.

### The setters

```JavaScript
   eqFx.setArrayValue = (fx, key, [ix, value], {int} = fx) => ({
      gain: _ => fx.setAt(int.bandNodes[ix], 'gain', value),
      detune: _ => fx.setAt(int.bandNodes[ix], 'detune', value),
      Q: _ => int.bandNodes[ix].Q.value = value
    }[key])

    eqFx.setValue = (fx, key, value, {int} = fx) => ({
      preset: nop //: NYI
    }[key])
```

We use two different sets of setters: one for the arrays and one for the non-arrays. The reason for this is that we have an extra parameter in value, the index. We want to have one setter functions for the array elements, not a different one for each, so we need the index. Also we can now refer our filter as `int.bandNodes[ix]` because they are constructed as an array (see the next point).

### Constructor

Before we define the constructor, we define a constant parameter object describing the equalizer's band frequencies for each variant:

```JavaScript
    const bandTable = {
      british4: {Q: 1, freqs: [80, 640, 2560, 8192]}, // 5120
      classic4: {Q: .5, freqs: [30, 240, 1920, 15360]},
      classic6: {Q: 1.2, freqs: [20, 80, 320, 1280, 5120, 15360]},
      classic10: {Q: 2.5, freqs: [31, 63, 125, 250, 500, 1000, 2000, 4000, 8000, 16000]}
    }

    eqFx.construct = (fx, pars, {int} = fx) => {
      int.bandNodes = []
      for (let i = 0; i < bands; i++) {
        const bandNode = waCtx.createBiquadFilter()
        bandNode.frequency.value = bandTable[variant + bands].freqs[i] 
        bandNode.type = 'peaking'
        bandNode.Q.value = bandTable[variant + bands].Q
        int['bandNode' + i] = int.bandNodes[i] = bandNode
      }
      connectArr(fx.start, ...int.bandNodes, fx.output)
    }
```

The constructor itself does nothing except creates the filter array for the equalizer and connects the array as a chain.

> The topology of the equalizer is quite simple: we use an array of 'peaking' biquad filters. Each one controls one band, so the 10-band equalizer has 10 biquad filters. The frequency parameter of the filters comes from the bandTable mentioned above, the Q and detune values are fixed except in the case of the British equalizer.

### Graphs

As we have lots of biquad filters, visualizing the filter response means displaying the frequency response curve for _each_ filters.


 


