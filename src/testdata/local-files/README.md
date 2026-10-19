These FLAC files contain two seconds of generated silence, with test tags.
`stereo-44100.flac` is playable. `stereo-48000.flac` is accepted once the
resampling update is carried in librespot; mono remains unsupported. The
scanner test checks metadata and channel support without fixing the engine's
supported sample rates. These files contain no recorded music.

Generated with FFmpeg's `anullsrc` filter, `-t 2 -c:a flac`, sample rates
44100 and 48000, and the `stereo` and `mono` channel layouts.
