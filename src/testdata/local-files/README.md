These FLAC files contain two seconds of generated silence, with test tags.
`stereo-44100.flac` is playable. The other files check librespot's sample-rate
and channel restrictions. They contain no recorded music.

Generated with FFmpeg's `anullsrc` filter, `-t 2 -c:a flac`, sample rates
44100 and 48000, and the `stereo` and `mono` channel layouts.
