In beeFx we use the following architecture:
* There is a common base or infrastructure (no effects).
* Effects can be added in separate files and they register themselves, something likes plugins work.

Let's see a quite simple example for an effect file:
```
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
    graphs: {}
  }
  biquadFx.graphs.freqGraph = {
    graphType: 'freq',
    filter: 'biquad',
    minDb: -43,
    maxDb: 53,
    diynamic: .8
  }
  //: const detuneFactor = Math.log(2) / 1200
  //: const hz = Math.pow2(detune / 1200)
  //: const detune = Math.log(hz) / Math.log(2) * 1200
  //: const detune = Math.log(hz) / detuneFactor
  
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
```
