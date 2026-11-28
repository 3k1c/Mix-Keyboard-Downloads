# Third-party notices

This repository distributes the official Mix Keyboard Android APK. The application source code is maintained separately.

The build pipeline compiles linguistic data from pinned revision `f84d3d34575fd585c967011eac4ec347c66ed0cf` of [Rime-Quick5-Setup by JACKCHAN000](https://github.com/JACKCHAN000/Rime-Quick5-Setup).

Upstream states that original code/configuration authored by JACKCHAN000 is MIT licensed, while original dictionaries, linguistic data, recalculated weights and trained models authored by JACKCHAN000 are CC BY 4.0. The upstream repository is multi-licensed and includes derived third-party data; applicable upstream notices remain in force.

The generated `mixkbd.db` is a build artifact derived from those dictionary sources. See the upstream LICENSE file for the complete multi-license statement and upstream attribution requirements.

## Offline voice

SenseVoice multilingual model (Chinese, English, Japanese, Korean, Cantonese), quantized release 2024-07-17 from [k2-fsa/sherpa-onnx `asr-models`](https://github.com/k2-fsa/sherpa-onnx). Source: [FunAudioLLM/SenseVoice](https://github.com/FunAudioLLM/SenseVoice) (MIT). Runtime: [sherpa-onnx 1.13.8](https://github.com/k2-fsa/sherpa-onnx) (Apache-2.0), including ONNX Runtime (MIT). License texts are bundled in app assets. Voice audio is recorded in memory and processed locally; it is not uploaded.

## English ranking data

English frequency weights in the SQLite dictionary were computed using [`wordfreq` 3.1.1 by Robyn Speer](https://github.com/rspeer/wordfreq) (Apache-2.0 code; its redistributed frequency data is Creative Commons Attribution-ShareAlike 4.0). We quantized English Zipf frequencies to integers and combined them with the existing Quick5 lexicon. The frequency-derived data in this database is offered under CC BY-SA 4.0. [License](https://creativecommons.org/licenses/by-sa/4.0/).
