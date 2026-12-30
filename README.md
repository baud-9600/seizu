<img src="screenshots/icon-512.png" width="96" alt="">

# Star Chart

The sky over you, drawn like a paper star atlas, with black marks on white you can read outdoors. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 12 or later.

| | | | |
|---|---|---|---|
| ![The whole sky](screenshots/1-chart.png) | ![Closer, facing north](screenshots/2-closer.png) | ![A planet, tapped](screenshots/3-object.png) | ![Settings](screenshots/4-settings.png) |

## Features

- **The sky:** nine thousand stars, constellation figures and names, the Sun, Moon and planets.
- **Tap anything:** for its name, magnitude, altitude and bearing.
- **Point:** hold the phone up with its back to the sky and see what is there.
- **Any time and place:** check what will be up tonight from somewhere else.
- **Zoom:** pinch or use the buttons, drag to move, double tap for the whole sky.
- **Layers:** boundaries, ecliptic, celestial equator, grid and altitude circles, each optional.
- **Dark mode:** white on black, if you want the night look.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Install

Download [seizu.apk](https://github.com/wanderwildwood/seizu/releases/latest/download/seizu.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium).

## Privacy

No internet permission, so nothing can leave the phone. No account, no ads and no tracking. Location is optional: you can type a latitude and longitude instead. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

A fork of [AndroidPlanisphere](https://github.com/tengel/AndroidPlanisphere) by Timo Engel, whose astronomy this is. Star data is the Yale Bright Star Catalog, 5th Revised Edition (Hoffleit and Warren). Icons are [Material Symbols](https://fonts.google.com/icons) (Apache 2.0). Interface with Mudita's [MMD](https://github.com/mudita/MMD).

[GPL-3.0-or-later](LICENSE). Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
