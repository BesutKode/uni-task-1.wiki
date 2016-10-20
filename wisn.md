Yast
====
GitHub Project: [yast/yast-translations](https://github.com/yast/yast-translations)

Other Information: Using [Dennis](https://github.com/willkg/dennis)

yast-sysconfig
--------------
GitHub Project: [yast/yast-sysconfig](https://github.com/yast/yast-sysconfig)

Translation Project Page: https://l10n.opensuse.org/projects/yast-sysconfig/

Bug Description: Invalid Variables

Command
```
dennis-cmd lint --errorsonly .
```

Output
```
dennis version 0.7
>>> Working on: /home/wisnu/Repos/besutkode/yast-translations/po/sysconfig/nl.po
E104: bad format character: % 
614:# /usr/lib/YaST2/clients/lan_inetd_custom.ycp:162
615:#: src/modules/Sysconfig.rb:1161
616:msgid "Restart of the service %s failed"
617:msgstr "Het opnieuw starten van service % is mislukt"

E202: missing variables: %s
614:# /usr/lib/YaST2/clients/lan_inetd_custom.ycp:162
615:#: src/modules/Sysconfig.rb:1161
616:msgid "Restart of the service %s failed"
617:msgstr "Het opnieuw starten van service % is mislukt"

Totals
  Errors:       2

Final totals
  Number of files examined:             78
  Total number of files with errors:     1
  Total number of errors:                2

Errors  Filename
     2  po (nl.po)
```

yast-docker
-----------
GitHub Project: [yast/yast-docker](https://github.com/yast/yast-docker)

Translation Project Page: https://l10n.opensuse.org/projects/docker/

Bug Description: Invalid Variables

Command
```
dennis-cmd lint --errorsonly .
```

Output
```
dennis version 0.7
>>> Working on: /home/wisnu/Repos/besutkode/yast-translations/po/docker/sk.po
E201: invalid variables: %u
211:#: src/lib/ydocker/main_dialog.rb:284
212:msgid "R&un"
213:msgstr "Sp%ustiť"

Totals
  Errors:       1

>>> Working on: /home/wisnu/Repos/besutkode/yast-translations/po/docker/id.po
E104: bad format character: % 
146:#: src/lib/ydocker/main_dialog.rb:141
147:msgid "Communication with docker failed with error: %s. Please try again."
148:msgstr "Komunikasi dengan docker gagal dengan kesalahan:% s. Silakan coba lagi."

E202: missing variables: %s
146:#: src/lib/ydocker/main_dialog.rb:141
147:msgid "Communication with docker failed with error: %s. Please try again."
148:msgstr "Komunikasi dengan docker gagal dengan kesalahan:% s. Silakan coba lagi."

E104: bad format character: % 
258:#: src/lib/ydocker/main_dialog.rb:315
259:#| msgid ""
260:#| "Do you really want\n"
261:#| "to quit the installation?"
262:msgid "Do you really want to delete image \"%s\"?"
263:msgstr "Apakah anda benar-benar ingin menghapus image \"% s\"?"

E202: missing variables: %s
258:#: src/lib/ydocker/main_dialog.rb:315
259:#| msgid ""
260:#| "Do you really want\n"
261:#| "to quit the installation?"
262:msgid "Do you really want to delete image \"%s\"?"
263:msgstr "Apakah anda benar-benar ingin menghapus image \"% s\"?"

Totals
  Errors:       4

>>> Working on: /home/wisnu/Repos/besutkode/yast-translations/po/docker/lt.po
E202: missing variables: %s
245:#: src/lib/ydocker/main_dialog.rb:315
246:msgid "Do you really want to delete image \"%s\"?"
247:msgstr "Tikrai pašalinti atvaizdį „s“?"

Totals
  Errors:       1

Final totals
  Number of files examined:             78
  Total number of files with errors:     3
  Total number of errors:                6

Errors  Filename
     4  po (id.po)
     1  po (sk.po)
     1  po (lt.po)
```