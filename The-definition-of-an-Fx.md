In beeFx we use the following architecture:
* There is a common base or infrastructure (no effects).
* Effects can be added in separate files and they register themselves, something likes plugins work.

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

On the screen the Biquad looks like this:

![](https://github.com/setalosas/beefx/blob/main/doc/biquad-s.png)

Now let's see the source step by step:

```
import {BeeFX, onWaapiReady} from '../beeproxy-esm.js'

onWaapiReady.then(waCtx => {
  const {connectArr, registerFxType} = BeeFX(waCtx)
```

First we import two functions from the beeFx 'infrastructure' (all beeFx core files are collected in the beeproxy-esm.js file for easier import).

`onWaapiReady` is a promise we have to wait for before registering, this will resolve if there is a valid (not suspended) Web Audio state (so we don't have to worry about the Audio Context, it's ready when we start). We need this as we cannot call the base (`BeeFX()`) without the context. (Of course only the first call will use this context and create the beeFx core itself - later calls will get back this instance -, but we don't know whether our module is the first to call it.)

From the beeFx core we can use different methods, the most important is the `registerFxType`, we will call this to let the beeFx know about us, but there are a few utilities too - like `connectArr`.

The `registerFxType('fx_biquad', biquadFx)` call only needs a name and an object describing our effect. The real task here is to create this object in this function.

This object is more of a class, this will be used by beeFx to construct instances of our effect. It can have a lot of properties for different puposes, in our case:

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

