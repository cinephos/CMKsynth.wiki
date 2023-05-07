### Welcome to the CMKsynth wiki!

* CMKSynth architecture provides 2 oscillators producing sin, saw, square, triangle and variable pulse width waves. `tablei` opcode reads tables generated with `ftgen` opcode. Variable PW waveforms are generated during performance cycles.
* Osc 2 can be turned on/off. 
* Osc 2 can be synced with Osc1. 
* A noise oscillator with an IIR low pass filter is also available. `noise` opcode is used.
* LFO oscillates up to 10 Hz and can be turned off/on. Sin, triangle and square waveforms available. LFO signal modulates frequency, amplitude, filter frequency and pulse width. The latter is snot implemented yet. `lfo` opcode is used.
* Low Pass Filter is a `moogladder2` opcode filter with resonance. Has it's own ADSR envelope. 
* ADSR envelope and gain are also  available for the signal output.
* Both envelopes are generated with `madsr` opcode.
* Presets can be saved locally.

### How the LPF filter works

The ADSR envelope modulates the frequency from the filter cut off frequency (equivalent to initial value=0 point of the ADSR envelope) to a max frequency which is determined by the amount of filter involved. This max frequency corresponds to the value=1 point of the ADSR envelope. According to Fred Welsh this amount of filter is a percentage of the maximum cut off frequency, when you turn the cut off knob to its maximum value. I implemented it as a point on a line between points (0,a) and (1,b). That is y = ( b - a ) * x + a.

For example: cutoff frequency = 100 Hz and the knob goes up to 20000 Hz. Then 80% = 16000 Hz.
The envelope modulates the filter’s frequency from 100 to 16000 Hz.

### Hard Syncing implementation

Hard Syncing Osc 2 to Osc 1 means that each time Osc 1 completes a period, it triggers Osc 2 to jump to the beginning of its period.

In order to implement this feature, I had to force operation at `ksmps=1`, that is generate one sample of signal at each loop, in order to capture the moment when Osc 1 completes a period. The trigger is provided by `syncphasor` opcode running with same frequency as Osc 1. A `reinit`, `rireturn` combination reinits Osc 2.
