Github Project : [godotengine/godot](https://github.com/godotengine/godot)

Translatation Project Page : https://hosted.weblate.org/projects/godot-engine/godot

Bug Description : Missing Variables

Command : `dennis-cmd lint --errorsonly .`

Output 1:

```
>>> Working on: /media/mzaini30/92280D15280CF9CD2/dev/besut kode/task 1/godot/bg.po
E202: missing variables: %s
1059:#: tools/editor/animation_editor.cpp
1060:msgid "Create NEW track for %s and insert key?"
1061:msgstr "Преход"

Totals
  Errors:       1
```

Output 2:

```
>>> Working on: /media/mzaini30/92280D15280CF9CD2/dev/besut kode/task 1/godot/fr.po
E201: invalid variables: %s
2234:#: tools/editor/editor_node.cpp
2235:msgid "%d more file(s) or folder(s)"
2236:msgstr "%s fichier(s) ou dossier(s) supplémentaire(s)"

E202: missing variables: %d
2234:#: tools/editor/editor_node.cpp
2235:msgid "%d more file(s) or folder(s)"
2236:msgstr "%s fichier(s) ou dossier(s) supplémentaire(s)"

Totals
  Errors:       2
```

Output 3:

```
>>> Working on: /media/mzaini30/92280D15280CF9CD2/dev/besut kode/task 1/godot/it.po
E104: bad format character: % 
2226:#: tools/editor/editor_node.cpp
2227:msgid "%d more file(s) or folder(s)"
2228:msgstr "% altri file o cartelle"

E202: missing variables: %d
2226:#: tools/editor/editor_node.cpp
2227:msgid "%d more file(s) or folder(s)"
2228:msgstr "% altri file o cartelle"

Totals
  Errors:       2
```

Output 4:

```
>>> Working on: /media/mzaini30/92280D15280CF9CD2/dev/besut kode/task 1/godot/pl.po
E202: missing variables: %d
1103:#: tools/editor/animation_editor.cpp
1104:msgid "Create %d NEW tracks and insert keys?"
1105:msgstr "Utworzyć NOWĄ ścieżkę i dodać klatkę kluczową?"

Totals
  Errors:       1
```

Output 5:

```
>>> Working on: /media/mzaini30/92280D15280CF9CD2/dev/besut kode/task 1/godot/ru.po
E104: bad format character: % 
1568:#: tools/editor/dependency_editor.cpp
1569:msgid ""
1570:"Resource '%s' is in use.\n"
1571:"Changes will take effect when reloaded."
1572:msgstr ""
1573:"Ресурсу '% s' используется.\n"
1574:"Изменения вступят в силу после перезагрузки."

E202: missing variables: %s
1568:#: tools/editor/dependency_editor.cpp
1569:msgid ""
1570:"Resource '%s' is in use.\n"
1571:"Changes will take effect when reloaded."
1572:msgstr ""
1573:"Ресурсу '% s' используется.\n"
1574:"Изменения вступят в силу после перезагрузки."

Totals
  Errors:       2
```

Other Information:

* Using [Dennis](https://github.com/willkg/dennis)
* Before I run this Dennis program, I download many (but not all) po files with this Python syntax:

```
import os

with open("list.txt") as download:
	list_download = download.read().splitlines()
	for x in list_download:
		os.system("wget 'https://raw.githubusercontent.com/godotengine/godot/master/tools/translations/'"+x+"'.po'")
```

and I list many po filename in `list.txt`:

```
ar
bg
bn
ca
cs
da
de
es
fa
fr
id
is
it
ja
ko
nb
pl
ro
ru
sk
sl
tr
```