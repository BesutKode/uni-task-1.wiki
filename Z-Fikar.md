###Z-Fikar ([https://github.com/Z-Fikar](https://github.com/Z-Fikar))
***

##Github Project : [samaaron](https://github.com/samaaron) / **[sonic-pi](https://github.com/samaaron/sonic-pi)**<br>
Translatation Page : [Sonic Pi](https://hosted.weblate.org/projects/sonic-pi) / **[Tutorial](https://hosted.weblate.org/projects/sonic-pi/tutorial/)** <br>
Bug Description : Missing Character<br>
Command : `D:\GitHub>dennis-cmd lint --errorsonly sonic-pi/etc/doc/lang`<br>
Output : <br>
```
>>> Working on: D:\GitHub\sonic-pi\etc\doc\lang\sonic-pi-tutorial-it.po
E102: missing right curly-brace: {` - Sposta il buffer a sinistra
8691:#: 10.2-Shortcut-Cheatsheet.md:24
8692:msgid "`M-{` - Switch buffer to the left"
8693:msgstr "`M-{` - Sposta il buffer a sinistra"

E103: missing left curly-brace: `M-}
8695:#: 10.2-Shortcut-Cheatsheet.md:25
8696:msgid "`M-}` - Switch buffer to the right"
8697:msgstr "`M-}` - Sposta il buffer a destra"

Totals
  Errors:       2

>>> Working on: D:\GitHub\sonic-pi\etc\doc\lang\sonic-pi-tutorial-ja.po
E102: missing right curly-brace: {` - 左のBufferに切り替え
7820:#: 10.2-Shortcut-Cheatsheet.md:24
7821:msgid "`M-{` - Switch buffer to the left"
7822:msgstr "`M-{` - 左のBufferに切り替え"

E103: missing left curly-brace: `M-}
7824:#: 10.2-Shortcut-Cheatsheet.md:25
7825:msgid "`M-}` - Switch buffer to the right"
7826:msgstr "`M-}` - 右のBufferに切り替え"

Totals
  Errors:       2

>>> Working on: D:\GitHub\sonic-pi\etc\doc\lang\sonic-pi-tutorial-nl.po
E102: missing right curly-brace: {` - Buffer naar links omwisselen
8710:#: 10.2-Shortcut-Cheatsheet.md:24
8711:msgid "`M-{` - Switch buffer to the left"
8712:msgstr "`M-{` - Buffer naar links omwisselen"

E103: missing left curly-brace: `M-}
8714:#: 10.2-Shortcut-Cheatsheet.md:25
8715:msgid "`M-}` - Switch buffer to the right"
8716:msgstr "`M-}` - Buffer naar links omwisselen"

Totals
  Errors:       2

>>> Working on: D:\GitHub\sonic-pi\etc\doc\lang\sonic-pi-tutorial-pl.po
E102: missing right curly-brace: {` - Przejdź do buforu po lewej stronie
8923:#: 10.2-Shortcut-Cheatsheet.md:24
8924:msgid "`M-{` - Switch buffer to the left"
8925:msgstr "`M-{` - Przejdź do buforu po lewej stronie"

E103: missing left curly-brace: `M-}
8927:#: 10.2-Shortcut-Cheatsheet.md:25
8928:msgid "`M-}` - Switch buffer to the right"
8929:msgstr "`M-}` - Przejdź do buforu po prawej stronie"

Totals
  Errors:       2

>>> Working on: D:\GitHub\sonic-pi\etc\doc\lang\sonic-pi-tutorial-ro.po
E102: missing right curly-brace: {` - Comuta la buffer-ul din stanga
8615:#: 10.2-Shortcut-Cheatsheet.md:24
8616:msgid "`M-{` - Switch buffer to the left"
8617:msgstr "`M-{` - Comuta la buffer-ul din stanga"

E103: missing left curly-brace: `M-}
8619:#: 10.2-Shortcut-Cheatsheet.md:25
8620:msgid "`M-}` - Switch buffer to the right"
8621:msgstr "`M-}` - Comuta la buffer-ul din dreapta"

Totals
  Errors:       2

Final totals
  Number of files examined:             11
  Total number of files with errors:     5
  Total number of errors:               10

Errors  Filename
     2  doc (sonic-pi-tutorial-ro.po)
     2  doc (sonic-pi-tutorial-pl.po)
     2  doc (sonic-pi-tutorial-nl.po)
     2  doc (sonic-pi-tutorial-ja.po)
     2  doc (sonic-pi-tutorial-it.po)
```
Other Information : Using [Dennis](https://github.com/willkg/dennis)

##Github Project : [unknown-horizons](https://github.com/unknown-horizons) / **[unknown-horizons](https://github.com/unknown-horizons/unknown-horizons)**<br>
Translatation Page : [Unknown Horizons](https://hosted.weblate.org/projects/uh) / **[Interface](https://hosted.weblate.org/projects/uh/uh/)** <br>
Bug Description : Invalid Variables<br>
Command : `D:\GitHub>dennis-cmd lint --errorsonly unknown-horizons/po/uh`<br>
Output : <br>
```
dennis version 0.7
>>> Working on: D:\GitHub\unknown-horizons\po\uh\ca@valencia.po
E201: invalid variables: {message}, {player}
866:#: content/gui/xml/ingame/widgets/captains_log.xml:45
867:msgid "Game messages"
868:msgstr "{player}: {message}"

Totals
  Errors:       1

Final totals
  Number of files examined:             45
  Total number of files with errors:     1
  Total number of errors:                1

Errors  Filename
     1  po (ca@valencia.po)
```
Other Information : Using [Dennis](https://github.com/willkg/dennis)

##Github Project : [hangoutsbot](https://github.com/hangoutsbot) / **[hangoutsbot-locales](https://github.com/hangoutsbot/hangoutsbot-locales)**<br>
Translatation Page : [Hangoutsbot](https://hosted.weblate.org/projects/hangoutsbot) / **[hangups](https://hosted.weblate.org/projects/hangoutsbot/hangups/)** <br>
Bug Description : Missing Character<br>
Command : `D:\GitHub>dennis-cmd lint --errorsonly hangoutsbot-locales`<br>
Output : <br>
```
>>> Working on: D:\GitHub\hangoutsbot-locales\sv\LC_MESSAGES\hangupsbot.po
E103: missing left curly-brace: <em>ange 1 parameter}
134:#: plugins/default.py:38
135:msgid "<em>supply 1 parameter</em>"
136:msgstr "<em>ange 1 parameter}</em>"

Totals
  Errors:       1

Final totals
  Number of files examined:             13
  Total number of files with errors:     1
  Total number of errors:                1

Errors  Filename
     1  sv (hangupsbot.po)
```
Other Information : Using [Dennis](https://github.com/willkg/dennis)
