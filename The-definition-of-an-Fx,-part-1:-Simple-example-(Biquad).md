In beeFx we use the following architecture:
* There is a common base or infrastructure (no specific effects defined here).
* Effects can be added in separate files and they register themselves, something like plugins work.

Let's see a quite simple example for an effect file, the biquad filter:

```JavaScript
import {BeeFX, onWaapiReady} from '../beeproxy-esm.js'

onWaapiReady.then(waCtx => {
  const {connectArr, registerFxType} = BeeFX(waCtx)

  const biquadOptions = [ //8#48d ------- WAU biquadFilter -------
    ['lowpass', 'lowpass [no gain]'],
    ['highpass', 'highpass [no gain]'],
    ['bandpass', 'bandpass [no gain]'],
    ['lowshelf', 'lowshelf, [no Q]'],
    ['highshelf', 'highshelf [no Q]'],
    ['allpass', 'allpass [no gain]'],
    ['notch', 'notch [no gain]'],
    ['peaking', 'peaking']
  ]
  const biquadFx = {
    def: {
      filterType: {defVal: 'peaking', type: 'strings', subType: biquadOptions},
      frequency: {defVal: 800, min: 20, max: 22050, subType: 'exp', unit: 'Hz'},
      detune: {defVal: 0, min: -600, max: 600, unit: 'cent', subType: 'int'},
      gain: {defVal: 0, min: -40, max: 40, unit: 'dB'},
      Q: {defVal: 1, min: .0001, max: 100, subType: 'exp'},
      freqGraph: {type: 'graph'}
    },
    midi: {pars: ['gain,Q', 'frequency,detune']},
    name: 'BiquadFilter',
    graphs: {
      freqGraph: {
        graphType: 'freq',
        filter: 'biquad',
        minDb: -43,
        maxDb: 53,
        diynamic: .8
      }
    }
  }
  biquadFx.setValue = (fx, key, value) => ({
    filterType: _ => fx.int.biquad.type = value,
    frequency: _ => fx.setAt('biquad', 'frequency', value),
    detune: _ => fx.setAt('biquad', 'detune', value),
    gain: _ => fx.setAt('biquad', 'gain', value),
    Q: _ => fx.int.biquad.Q.value = value
  }[key])
    
  biquadFx.construct = (fx, pars, {int} = fx) => {
    int.biquad = waCtx.createBiquadFilter()
    connectArr(fx.start, int.biquad, fx.output)
  }
  registerFxType('fx_biquad', biquadFx)
})
```
([On coding style]())

On the playground ui the Biquad looks like this:

![](https://github.com/setalosas/beefx/blob/main/doc/biquad-s.png)

Now let's see the source step by step:

```JavaScript
import {BeeFX, onWaapiReady} from '../beeproxy-esm.js'

onWaapiReady.then(waCtx => {
  const {connectArr, registerFxType} = BeeFX(waCtx)
```

First we import two functions from the beeFx 'infrastructure' (all beeFx core files are collected in the beeproxy-esm.js file for easier import).

`onWaapiReady` is a promise we have to wait for before registering, this will resolve if there is a valid (not suspended) Web Audio state (so we don't have to worry about the Audio Context, it's ready when we start). We need this as we cannot call the base (`BeeFX()`) without the context. (Of course only the first call will use this context and create the beeFx core itself - later calls will get back this instance -, but we don't know whether our module is the first to call it.)

From the beeFx core we can use different methods, the most important is the `registerFxType`, we will call this to let the beeFx know about us, but there are a few utilities too - like `connectArr`.

The `registerFxType('fx_biquad', biquadFx)` call only needs a name and an object describing our effect. The real task here is to create this object in this function.

This object is more of a class, this will be used by beeFx to construct instances of our effect. It can have a lot of properties for different purposes, in our case it's like this:

```JavaScript
  const biquadFx = {
    def: {
      filterType: {defVal: 'peaking', type: 'strings', subType: biquadOptions},
      frequency: {defVal: 800, min: 20, max: 22050, subType: 'exp', unit: 'Hz'},
      detune: {defVal: 0, min: -600, max: 600, unit: 'cent', subType: 'int'},
      gain: {defVal: 0, min: -40, max: 40, unit: 'dB'},
      Q: {defVal: 1, min: .0001, max: 100, subType: 'exp'},
      freqGraph: {type: 'graph'}
    },
    midi: {pars: ['gain,Q', 'frequency,detune']},
    name: 'BiquadFilter',
    graphs: {
      freqGraph: {
        graphType: 'freq',
        filter: 'biquad',
        minDb: -43,
        maxDb: 53,
        diynamic: .8
      }
    }
  }
```
The most important part of object is the def property. This hold the state properties of the effect. More exactly: it holds the state properties which we want beeFx to manage. These state properties can be displayed on the ui (if there is an ui), and values can be saved / restored or manipulated by beeFx.

For each state property we can define quite a few parameters, like (note: this is not a reference, just an example):
* min, max and `default values of the property
* type of the property (this is float by default)
* hints for the ui , like:
  * `subType: 'exp'` - this means that this value should be set with an exponential control (slider) on the ui
  * `unit: 'dB'` - this will be displayed on the ui control too

When the beeFx playground ui renders a widget for our Fx instance, it will use these parameters. Given these parameters the rendering is automatic, no need to define a layout for the Fx, it will be constructed from the state properties defined with the help of the optional extra parameteres - and in the same order.

Apart from `def`, there are other properties here (and a lot more can be added as it can be seen in more complex effects):
* `name` - the name of the effect for the ui - else it's generated automatically from the internal name (what we gave in the registering call)
* `midi` - midi controller assignment for selected properties (it's a very rudimental experimential interface ATM)
* `graphs` - description of the graphs we defined in the `def` section. (See ->)

A complete reference of the object properties used for registration can be found (->).

The next section is the `setValue` method for the state properties:

```JavaScript
  biquadFx.setValue = (fx, key, value) => ({
    filterType: _ => fx.int.biquad.type = value,
    frequency: _ => fx.setAt('biquad', 'frequency', value),
    detune: _ => fx.setAt('biquad', 'detune', value),
    gain: _ => fx.setAt('biquad', 'gain', value),
    Q: _ => fx.int.biquad.Q.value = value
  }[key])
```

If any state property is set - from external or internal callers - beeFx stores the new value - in theory we don't have to do anything with it. But of course state changes has consequences or side effects - and these methods are handling this.

For example if the user changes the frequency value of the filter on the ui or with a direct call, beeFx will store the new value and will update the user interface. But we also need _actually_ set the frequency value of the BiquadFilter audio node - this is the method where it's happening.

Note that we return a different setter function for each state property - sometimes these are just noops, sometimes we call a more complex internal logic. In the very simple case of the BiquadFilter we set them through universal methods exposed by beeFx (e.g. the `setAt` method will call `setTargetAt` method of the Web Audio API, so the change will be gradual to avoid clicks and distortion.)

The final part of the definition is the constructor. BeeFx will call this once for each Fx instance.

```JavaScript
  biquadFx.construct = (fx, pars, {int} = fx) => {
    int.biquad = waCtx.createBiquadFilter()
    connectArr(fx.start, int.biquad, fx.output)
  }
```

It just creates a BiquadFilter audio node and connects it. `fx.start` and `fx.output` are predefined in and ouit points (gains) managed by beeFx for every Fx. We used the `connectArr` method from `BeeFX()` which is a shortcut if we want to connect a sequence (array) of audio nodes.

And that's it. Our Fx (Fx type or Fx class) is ready for use. See a basic code sample to use it:
```JavaScript
  const filter = BeeFX.newFx('fx_biquad') // we could define initial values here in the second argument
  filter.setValue('frequency', 440)
  anySourceNode.connect(filter)
  filter.connect(anyDestNode)
```

See an example for a more complex filter here (->)