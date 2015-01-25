
[![3-tcsynth](https://cloud.githubusercontent.com/assets/2152766/5890986/0881ebce-a472-11e4-9935-c41e224caed6.gif)](http://youtu.be/JPvroE_1G48)

*Click to play with audio*

## Terminal Synthesizer

The goal of this project is to implement a monophonic synthesizer called "tc_synth" to be run via a terminal on Windows, Linux and OSX.

The following features MUST be included:

- The sound to be played is a sine wave
- Keys C3 to C4, including black keys
- Playable on a keyboard - QWERTY for white keys, 12345 for black keys

### Extra Credit

As the possibilities of this project are so great, optional features are divided into three tiers, each building upon the next and with increased (perceived) difficulty.

| Tier 1                            | Tier 2                    | Tier 2
|-----------------------------------|---------------------------|-------------------------|
| Volume Knob                       | Midi input                | Editable wave
| Square and Saw Waves              | Pressure sensitivity      | Mix multiple waves
| Polyphony                         | Delay                     | Enveloping
| Record and play back n-seconds    | Multi-track               | Audio input

## Implementations Alternatives

Below is a list of potential libraries/APIs to use in our implementation.

- [Xaudio2][] (Windows, Windows Phone, Xbox)
- [DirectSound][] (< Windows XP)
- [ALSA][] (Linux)
- [PortAudio][] (Cross-platform)
- [libsndfile][] (For reading sound-files)

[Xaudio2]: http://en.wikipedia.org/wiki/XAudio2
[DirectSound]: http://en.wikipedia.org/wiki/DirectSound
[ALSA]: http://www.alsa-project.org/main/index.php/Main_Page
[PortAudio]: http://www.portaudio.com/
[libsndfile]: http://www.mega-nerd.com/libsndfile/