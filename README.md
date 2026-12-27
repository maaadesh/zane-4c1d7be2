# Zane

This is where the Zane app gets its updates from. Zane is a private assistant that lives on its owner's phone.

The app looks at the newest [release](../../releases/latest) by itself. It only takes what is signed with its own key, so a copy of this place can't change anything on the phone. Nothing about the owner is stored here: what Zane knows stays on the phone.

## What lies in a release

- `zane-<version>.zip`: his mind and his looks, for small updates
- `zane.apk`: the whole Android app, for big updates
- `zane.json`: the signed list of both
- `zane-<version>-source.zip`: the source code of everything, with its tests

## Licences

- The code is free software under the [GNU General Public License 3.0](LICENSE).
- The dragon, his pictures and his name belong to Zane's owner and aren't covered by that licence.
- The app contains sherpa-onnx 1.13.8, unchanged from its makers. It is under the Apache License 2.0 and contains espeak-ng, which is under the GNU General Public License 3.0. Their source code: [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/tree/v1.13.8), whose `cmake/espeak-ng-for-piper.cmake` names the exact version of [espeak-ng](https://github.com/csukuangfj/espeak-ng).
- The networks that listen for "Hey Zane" build on [openWakeWord](https://github.com/dscripka/openWakeWord) and are under CC BY-NC-SA 4.0: for private use, not for sale.
- Everything else is listed in the app under `assets/licences.txt`.
