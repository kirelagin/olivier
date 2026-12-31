<!--
SPDX-FileCopyrightText: 2026 Kirill Elagin <https://kir.elagin.me/>
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Three lives of Olivier _(olivier)_

An illustrated New Year’s card comparing three versions of Olivier salad in Russian and English.

What became of the hazel grouse? In Baar, it’s a roast chicken thigh. In a Soviet
kitchen, it’s a slice of Doktorskaya sausage. The capers make it as far as Baar.

The Moscow menu follows a diner’s recollection published in *Наша пища* in 1894,
not a recipe in Lucien Olivier’s own hand. Open the notes at the foot of the
card for the sources.

## Install

Save [index.html](index.html) and open it in a browser with JavaScript enabled.
The illustrations, fonts, and scripts are embedded, so the card works offline.

To host it, copy just that file into your web root. For example, to prepare the
same directory as [GitLab Pages](.gitlab-ci.yml):

```sh
mkdir -p public
cp index.html public/
```

## Usage

Switch between the Hermitage, Baar, and the USSR. The left column stays in
Moscow. Select “Changes only” in either later menu to hide unchanged ingredients.

On a touchscreen, swipe left across the card for the next menu or right for
the previous one. Use Back and Forward to revisit menus. Changing the language
updates the current menu without adding a step to your browser’s history.

On the web, “Copy link to this menu” keeps the selected menu and language.
For example, append one of these fragments to the page address:

```text
#1894      #1894-en
#baar      #baar-en
#ussr      #ussr-en
```

The first column opens the card in Russian, and the second in English.

## Contributing

Questions and corrections are welcome in the issue tracker. Pull requests are
welcome too. Please cite sources for historical changes, check both languages,
and keep the card usable as a single offline file.

## License

© 2026 [Kirill Elagin](https://kir.elagin.me/). The card, documentation, and
publishing configuration are licensed under [Creative Commons
Attribution-ShareAlike 4.0 International (CC-BY-SA-4.0)](LICENSES/CC-BY-SA-4.0.txt).

The embedded Cormorant Garamond, Oswald, Golos Text, and Caveat fonts remain
under the [SIL Open Font License 1.1 (OFL-1.1)](LICENSES/OFL-1.1.txt). Their
copyright notices and licence text travel with the card in `index.html`.
