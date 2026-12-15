# Channel Sampler

The Channel Sampler processes audio in two stages: offline cached tools and real-time polyphonic playback.

[Home](Home) | [User Guide](User-Guide) | [Channel-Rack](Channel-Rack) | [Audio Interface and Recording](Audio-Interface-and-Recording)

## SMP: precomputed tools

The SMP stage can rebuild an offline sample cache for resampling, trimming, fades, polarity, reverse, normalization, DSP tools, and stretching.

Large jobs run on a cancellable background thread. Short buffers and identity settings process immediately or bypass the cache.

Tools run in this order:

1. Load resample
2. Boundary trim
3. Silence gate
4. DC offset removal
5. Polarity reversal
6. Stereo promotion/swap
7. Reverse
8. Stereo fade
9. Legacy valve/Tools DSP
10. Fades and crossfade
11. Normalize
12. Time stretching

## Stretch modes

| Mode | Character |
| --- | --- |
| Resample | Coupled speed and pitch |
| Stretch | Real-time pitch/tempo decoupling |
| Stretch Pro | Offline/real-time stretch with optional FORMANT control |
| e3 generic | WSOLA overlap-add |
| e3 mono | Mono WSOLA overlap-add |
| Slice stretch | Transient/cue slicing across stretch and tempo controls |
| Slice map | Cue-marker beat mapping |

## INS: envelopes and filtering

INS provides five DAHDSR articulators and tempo-synced sine LFOs for Pan, Volume, Mod X, Mod Y, and Pitch.

A 2-channel state-variable filter supports Low Pass, Band Pass, and High Pass modes with automatable cutoff and resonance.

## MISC: voice allocation

MISC controls include:

- Cut groups and cut-by groups
- Maximum polyphony
- Oldest-voice stealing
- Portamento and slide time
- Circular or linear panning behavior
- Channel gain, pan, mute, and Mixer bus routing

The real-time voice engine uses the audio thread without locks or heap allocation.

## Waveform workspace

The waveform view provides:

- A 4096-bin peak mipmap
- Beat grid and loop boundaries
- Start-offset editing
- Tempo-sync loop telemetry
- Sample rate, bit depth, peak, and reverse metadata
- Mouse-wheel zoom and overview navigation
- Audition and stop audition controls

Double-click a Playlist audio clip or choose **Open in Channel Sampler** to edit the live linked audio source.

## Persistence and export

Sampler settings persist in project schema v10 and later. WAV export rebuilds cached audio at the target export sample rate and supports loop/cue metadata.
