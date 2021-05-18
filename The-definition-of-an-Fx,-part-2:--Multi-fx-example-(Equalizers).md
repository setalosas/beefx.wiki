Of course it's possible to define more than one Fx in a module. (Or split it into multiple ones.) What defines an Fx is the call to registerFxType call no matter of the structure of the modules.

A typical case for effect definition when we want to register different versions of the same effect with small differences between them. Sometimes this differentiation can be done with the state properties, sometimes it is easier to make separate Fxs. For example we have 4-, 6- or 10-band equalizers, in this case we will define them as stand-alone components.

In order to do this we can use factory-factoring functions (almost High Order Components). Let's see the source for the equalizetors (we have for different ones of them, 4-, 6-, 10-band and British 4-band):

```JavaScript
import {Corelib, BeeFX, onWaapiReady} from '../beeproxy-esm.js'

const {nop, getIncArray} = Corelib

onWaapiReady.then(waCtx => {
  const {registerFxType} = BeeFX(waCtx)
  
  const eqPresetNames = [['flat', 'flat']] //: not yet
  
  const createEqualizer = ({name, variant, bands}) => { //8#482 ------equalizer type factory ------
    const eqFx = {
      def: {
        ...(variant === 'classic' ? {
          preset: {defVal: eqPresetNames[0][1], type: 'strings', subType: eqPresetNames},
          gain: {defVal: 0, min: -24, max: 24, arrayIx: [0, bands - 1], unit: 'dB'}
        } : {
          gain: {defVal: 0, min: -24, max: 24, arrayIx: [0, bands - 1], unit: 'dB'},
          detune: {defVal: 0, min: -1200, max: 1200, arrayIx: [0, bands - 1], unit: 'cent', color: 120},
          Q: {defVal: 1, min: .01, max: 100, arrayIx: [0, bands - 1], subType: 'exp'}
        }),
        multiGraph: {type: 'graph'}
      },
      midi: {arrays: variant === 'classic' ? 'gain' : 'gain,detune,Q'},
      name,
      graphs: {}
    }
    const getColor = (huePt, sat, lite) => {
      const hue = Math.round(huePt *  360)
      const darkness = 40 - Math.abs(255 - hue)//: primitive correction for perceived lightness
      if (darkness > 0) {
        lite += (100 - lite) * darkness / 40 / 2  //: in the radius(40) of hue 255
      }
      return `${hue}, ${sat}%, ${lite}%`
    }
    eqFx.graphs.multiGraph = getIncArray(0, bands - 1).map(ix => ({
      graphType: 'freq',
      filter: 'bandNode' + ix,
      minDb: -26,
      maxDb: 28,
      diynamic: .8,
      renderSet: {doClear: ix === 0, doGrid: ix === 0, doGraph: true},
      phaseCurveColor: `hsla(${getColor(ix / bands, 99, 75)}, .5)`,
      magCurveColor: `hsl(${getColor(ix / bands, 90, 55)})`
    }))
    
    //: That array extraction is confusing.
    
    eqFx.setValue = (fx, key, varr, {int} = fx, [ix = -1, value] = varr.map ? varr : []) => ({
      preset: nop, //: fx.setValueArray!
      gain: _ => ix !== -1 && fx.setAt('bandNode' + ix, 'gain', value),
      detune: _ => ix !== -1 && fx.setAt('bandNode' + ix, 'detune', value),
      Q: _ => ix !== -1 && (int['bandNode' + ix].Q.value = value)
    }[key])
    
    const bandTable = {
      british4: {Q: 1, freqs: [80, 640, 2560, 8192]}, // 5120
      classic4: {Q: .5, freqs: [30, 240, 1920, 15360]},
      classic6: {Q: 1.2, freqs: [20, 80, 320, 1280, 5120, 15360]},
      classic10: {Q: 2.5, freqs: [31, 63, 125, 250, 500, 1000, 2000, 4000, 8000, 16000]}
    }
    eqFx.construct = (fx, pars, {int} = fx) => {
      let prevNode = fx.start
      for (let i = 0; i < bands; i++) {
        const bandNode = waCtx.createBiquadFilter()
        bandNode.frequency.value = bandTable[variant + bands].freqs[i] 
        bandNode.type = 'peaking'
        bandNode.Q.value = bandTable[variant + bands].Q
        prevNode.connect(bandNode)
        prevNode = bandNode
        int['bandNode' + i] = bandNode 
      }
      prevNode.connect(fx.output) 
    }
    return eqFx
  }
  registerFxType('fx_eq4',
    createEqualizer({name: 'Equalizer (classic 4-band)', variant: 'classic', bands: 4}))
  registerFxType('fx_eq6',
    createEqualizer({name: 'Equalizer (classic 6-band)', variant: 'classic', bands: 6}))
  registerFxType('fx_eq10',
    createEqualizer({name: 'Equalizer (classic 10-band)', variant: 'classic', bands: 10}))
  registerFxType('fx_eqb4',
    createEqualizer({name: 'Equalizer (British 4-band)', variant: 'british', bands: 4}))
})
```