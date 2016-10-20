Github Project : [mypaint/libmypaint](https://github.com/mypaint/libmypaint)

Translatation Project Page : https://hosted.weblate.org/engage/mypaint/

Bug Description : Invalid Variables

Command : `dennis-cmd lint --errorsonly .`

Output:

```
>>> Working on: /media/mzaini30/92280D15280CF9CD2/dev/besut kode/task 1/libmypaint/hu.po
E201: invalid variables: %-o
480:#: ../brushsettings-gen.h:36
481:msgid ""
482:"how much this tool behaves like an eraser\n"
483:" 0.0 normal painting\n"
484:" 1.0 standard eraser\n"
485:" 0.5 pixels go towards 50% transparency"
486:msgstr ""
487:"Mennyire fog ez az eszköz radírként viselkedni.\n"
488:" 0.0 sima festés\n"
489:" 1.0 radír\n"
490:" 0.5 a pixelek az 50%-os átlátszóság felé közelítenek"

Totals
  Errors:       1

Final totals
  Number of files examined:             31
  Total number of files with errors:     1
  Total number of errors:                1

Errors  Filename
     1  task 1 (hu.po)
```

Other Information:

* Using [Dennis](https://github.com/willkg/dennis)
* Before I run this Dennis program, I download all po files with this Python syntax:

```
import os

with open("list.txt") as download:
	list_download = download.read().splitlines()
	for x in list_download:
		os.system("wget 'https://raw.githubusercontent.com/mypaint/libmypaint/master/po/'"+x+"'.po'")
```

and I list all po filename in `list.txt`:

```
ar
ca
cs
da
de
en_CA
en_GB
es
fa
fi
fr
he
hu
id
it
ja
ko
nb
nn_NO
pl
pt_BR
ro
ru
sc
sk
sl
sv
tr
uk
zh_CN
zh_TW
```