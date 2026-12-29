# Zane

This is where the Zane app gets its updates from. Zane is a private assistant that lives on its owner's phone.

The app looks into the folder [updates](updates) by itself. It only takes what is signed with its own key, so nobody else can put anything on the phone from here. Nothing about the owner is stored here. What Zane knows stays on the phone, with one exception that the owner decides on: when they turn on his online brain, what he is asked, what he knows that fits it, and the buttons he sees while he works in an app go to that service over the internet.

## What lies in `updates`

- `zane.json`: the signed list of the newest version
- `zane-<version>.zip`: his mind and his looks, as readable source code, for small updates
- `zane-<version>.apk`: the whole Android app, for big updates
- `zane-<version>-source.zip`: the source code of everything, with its tests

## Licences

- The code is free software under the [GNU General Public License 3.0](LICENSE).
- The phoenix, his pictures and his name belong to Zane's owner and aren't covered by that licence.
- The app contains sherpa-onnx 1.13.8, unchanged from its makers. It is under the Apache License 2.0 and contains espeak-ng, which is under the GNU General Public License 3.0. Their source code: [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/tree/v1.13.8), whose `cmake/espeak-ng-for-piper.cmake` names the exact version of [espeak-ng](https://github.com/csukuangfj/espeak-ng).
- His natural voice is made by [xn-ptts](https://github.com/gradium-ai/xn-ptts) 0.10.2, under the MIT License or the Apache License 2.0. The voice itself, Phonon, is under the Apache License 2.0 and is fetched by the app.
- The networks that listen for "Hey Zane" build on [openWakeWord](https://github.com/dscripka/openWakeWord) and are under CC BY-NC-SA 4.0: for private use, not for sale.
- Everything else is listed in the app under `assets/licences.txt`.
