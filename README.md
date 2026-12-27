# Zane

This is where the Zane app gets its updates from. Zane is a private assistant that lives on its owner's phone.

The app looks into the folder [updates](updates) by itself. It only takes what is signed with its own key, so nobody else can put anything on the phone from here. Nothing about the owner is stored here: what Zane knows stays on the phone.

## What lies in `updates`

- `zane.json`: the signed list of the newest version
- `zane-<version>.zip`: his mind and his looks, as readable source code

## Licence

The code is free software under the [GNU General Public License 3.0](LICENSE). The dragon, his pictures and his name belong to Zane's owner and aren't covered by that licence.
