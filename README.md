# cinnamon-applet-cinnamenu

Arch package of [Cinnamenu](https://cinnamon-spices.linuxmint.com/applets/view/322),
the menu applet of the BigCommunity Cinnamon desktop. The applet is developed
in [linuxmint/cinnamon-spices-applets](https://github.com/linuxmint/cinnamon-spices-applets/tree/master/Cinnamenu%40json).

`Cinnamenu@json/` is the content of the Cinnamon Spices archive without its
`4.0` directory, which only Cinnamon older than 5.8 loads.
The package installs it system-wide, in
`/usr/share/cinnamon/applets/Cinnamenu@json`, with its translations in
`/usr/share/locale`.

## Updating to a new upstream release

1. Replace `Cinnamenu@json/` with the content of
   <https://cinnamon-spices.linuxmint.com/files/applets/Cinnamenu@json.zip>,
   leaving `4.0` out.
2. In `pkgbuild/PKGBUILD`, set `pkgver` to `version` in
   `Cinnamenu@json/metadata.json` and reset `pkgrel` to 1.
