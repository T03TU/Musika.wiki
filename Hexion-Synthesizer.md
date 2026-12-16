# Hexion Synthesizer

Hexion is Musika's six-operator FM/RM synthesizer. It opens with the Neuro FM Bass preset and can be loaded as a Channel Rack instrument.

[Home](Home) | [User Guide](User-Guide) | [Automation Clips](Automation-Clips) | [Channel Rack](Channel-Rack)

## Add and play Hexion

- Drag Hexion from `PLUGINS -> Generators` into the workspace or Channel Rack.
- Draw notes in the Piano Roll.
- Play with typing piano or MIDI.
- Open the editor from **Open instrument** in the Channel panel.

Hexion output follows channel gain, pan, mute, and Mixer destination.

## Editor tabs

| Tab | Controls |
| --- | --- |
| MAIN | Quality, envelopes, Gibbs, legato, glide, pitch, unison, level, EQ |
| OP 1-6 | Oscillator shape, harmonics, phase, and articulation |
| FILT 1-3 | Filter topology, spline response, routing, and articulation |
| FX | Chorus, three delays, reverb |

The X/Y pad is available on every tab. The matrix remains visible for routing and modulation.

Drag dials vertically or use arrow keys. Arrow adjustments are 1%; hold Shift for 10%. Double-click resets a control.

## Operators

The modulation matrix supports FM and RM between operators.

- FM uses source-column phase modulation on receiving rows.
- RM uses bipolar multiplication.
- F1-F3 receive operator output at 0-100%.
- Each row has Pan, FX send, and direct OUT send.

Operators support sine, triangle, saw, square, pulse, harmonic folding, noise blending, additive spectra, and pluck synthesis.

Each operator can modulate Pan, Volume, outgoing Modulation, Pitch, Phase, and Damping through envelopes, LFOs, key/velocity curves, X/Y curves, unison curves, and random curves.

## Filters

Hexion includes:

- Chocolate trapezoidal state-variable low-pass
- Lime low-pass/high-pass saturation
- Vanilla low/high shelving, peak, notch, band-pass, and all-pass modes
- Mango nonlinear feedback low-pass
- Cherry feedback phaser

Filters can be serial or routed through the matrix. Cutoff ranges from 20 Hz to 20 kHz; resonance spans 0 to 1.

## Effects

### Chorus

Up to nine taps with configurable depth, speed, base delay, spread, cross-mix, and wet level.

### Delay

Three delays support 1-4,000 ms or beat timing, feedback, normal/invert/ping-pong modes, offset, feedback low-pass, and wet level.

### Reverb

Reverb controls include color, low/high cut, pre-delay, size, diffusion, decay, damping, and wet level.

## Quality and export

- Draft quality controls playback.
- Render quality controls WAV export.
- Draft defaults to 2x oversampling with HQ Draft envelopes off.
- Render defaults to 8x oversampling with HQ Render envelopes on.
- Hexion uses event-chunked, voice-outer block synthesis.
- Releasing silent voices are culled automatically, and stolen voices use short de-click decay.
- Filter waveshapers can use a pre-baked 512-step lookup table.
- Hexion output uses contiguous half-band decimation before block-based host-rate effects.
- Lower Draft quality or disable HQ Draft envelopes if CPU approaches 100%.

Projects store Hexion patches in schema v8, including controls, harmonics, curves, matrix, and quality settings. Export instantiates separate Hexion runtimes and ends at the final Playlist clip. Leave trailing arrangement time for release and effects tails.
