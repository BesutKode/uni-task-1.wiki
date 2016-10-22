Github Project : [GNUSim8085](https://github.com/GNUSim8085/GNUSim8085) <br>
Translatation Page : https://hosted.weblate.org/projects/gnusim8085/translations/ <br>
Bug Description : Missing Character<br>
Command : `dennis-cmd lint --errorsonly gnusim8085-translations-fr.po`  <br>
Output : <br>
```
E104: bad format character: % 
610:#: src/file-op.c:63
611:#, c-format
612:msgid "Failed to open <%s>"
613:msgstr "Impossible d'ouvrir <% s>"

E202: missing variables: %s
610:#: src/file-op.c:63
611:#, c-format
612:msgid "Failed to open <%s>"
613:msgstr "Impossible d'ouvrir <% s>"

E104: bad format character: % 
619:#: src/file-op.c:157
620:#, c-format
621:msgid "Failed to save <%s>"
622:msgstr "Impossible d'enregistrer <% s>"

E202: missing variables: %s
619:#: src/file-op.c:157
620:#, c-format
621:msgid "Failed to save <%s>"
622:msgstr "Impossible d'enregistrer <% s>"

Totals
  Errors:       4 
```
Other Information : Using [Dennis](https://github.com/willkg/dennis)

***

Github Project : [GNUSim8085](https://github.com/GNUSim8085/GNUSim8085) <br>
Translatation Page : https://hosted.weblate.org/projects/gnusim8085/translations/ <br>
Bug Description : endpunc: Different punctuation at the end<br>
Command : `pofilter de.po -t endpunc`  <br>
Output : <br>

**2 Bug**

```
# (pofilter) endpunc: Different punctuation at the end
#: src/interface.c:1339
msgid "1. How to use this simulator?"
msgstr "1. Benutzung des Simulators"

# (pofilter) endpunc: Different punctuation at the end
#: src/interface.c:1352
msgid "A short tutorial on writing assembly code!"
msgstr "Eine kurze Einführung zur Programmierung in Assemblersprache"

```
Other Information : Using [pofilter](http://docs.translatehouse.org/projects/translate-toolkit/en/latest/commands/pofilter.html)


