Github Project : [GNUSim8085](https://github.com/GNUSim8085/GNUSim8085) <br>
Translatation Page : https://hosted.weblate.org/projects/gnusim8085/translations/ <br>
Bug Description : Missing Variables, bad format character <br>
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

