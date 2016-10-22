Bug : 1

Github Repository : [Zukero/andors-trail.git](https://github.com/Zukero/andors-trail.git)

Transalation Project Page : [https://hosted.weblate.org/projects/andors-trail/game-content/](https://hosted.weblate.org/projects/andors-trail/game-content/)

Bug Description : Missing Character

Command I Used : 
```bash
dennis-cmd lint --errorsonly andors-trail/AndorsTrail/assets/translation/
```

Output : 

```bash
E103: missing left curly-brace: Tiqui kennt stinkenden Mensch mit Kisten. [zeigt in die Richtung, in der Aulowenn sich befindet}
25499:#: conversationlist_tiqui.json:tiqui13
25500:msgid ""
25501:"Tiqui knows smelly person with crates. [points in the direction to where "
25502:"Aulowenn is]"
25503:msgstr ""
25504:"Tiqui kennt stinkenden Mensch mit Kisten. [zeigt in die Richtung, in der "
25505:"Aulowenn sich befindet}"

Totals
  Errors:       1

```

Other Information:

* Using [Dennis](https://github.com/willkg/dennis)
* Assume you run this command at root repository.
* Command in above, will check all translation. I have downloaded repository with git clone. You can simply just downloaded the translation.


***

Bug : 3

Github Repository : [bbidulock/icewm](https://github.com/bbidulock/icewm)

Transalation Project Page : [https://l10n.opensuse.org/projects/icewm/](https://l10n.opensuse.org/projects/icewm/)

Bug Description : Missing Variables

Command I Used : 
```bash
dennis-cmd lint --errorsonly po
```

Output : 

```bash
>>> Working on: /home/bervianto/Documents/besut-kode/icewm/po/ast.po
E202: missing variables: %d
304:#: src/icesh.cc:435
305:#, c-format
306:msgid "Workspace out of range: %d"
307:msgstr "Estaya de trabayu fuera de rangu: %s"

E201: invalid variables: %s
304:#: src/icesh.cc:435
305:#, c-format
306:msgid "Workspace out of range: %d"
307:msgstr "Estaya de trabayu fuera de rangu: %s"

Totals
  Errors:       2

>>> Working on: /home/bervianto/Documents/besut-kode/icewm/po/be.po
E201: invalid variables: %-ld
300:#: src/icesh.cc:316
301:#, c-format
302:msgid "Named symbols of the domain `%s' (numeric range: %ld-%ld):\n"
303:msgstr "Прайменаваныя сымбалі вобласьці `%s' (лікавы дыяпазон: %ld%-ld):\n"

...

Totals
  Errors:       4

...

E202: missing variables: %d, %s
503:#: src/icesound.cc:582
504:#, c-format
505:msgid "Error <%d> while uploading `%s:%s'"
506:msgstr "`%2$s:%3$s' をアップロードする際にエラーが発生しました <%1$d>"

...

Totals
  Errors:      18

```

Other Information:

* Using [Dennis](https://github.com/willkg/dennis)
* Assume you run this command at root repository.
* Command in above, will check all translation. I have downloaded repository with git clone. You can simply just downloaded the translation.
* Some false positive hidden in output


***

Bug : 3

Github Repository : [openSUSE/kiwi](https://github.com/openSUSE/kiwi)

Transalation Project Page : [https://l10n.opensuse.org/projects/kiwi/master/](https://l10n.opensuse.org/projects/kiwi/master/)

Bug Description : End punc and missing variable

Command I Used : 
```bash
pofilter kiwi.po --excludefilter=untranslated
```

Output : 

```bash
processing 1 files...
msgid ""
msgstr ""
"Project-Id-Version: @PACKAGE@\n"
"Report-Msgid-Bugs-To: \n"
"POT-Creation-Date: 2006-05-15 15:07+0200\n"
"PO-Revision-Date: 2002-10-08 13:38+0200\n"
"Last-Translator: I Made Wiryana <made@nakula.rvs.uni-bielefeld.de>\n"
"Language-Team: Indonesian <i18n@suse.de>\n"
"Language: id\n"
"MIME-Version: 1.0\n"
"Content-Type: text/plain; charset=UTF-8\n"
"Content-Transfer-Encoding: 8bit\n"
"Plural-Forms: nplurals=1; plural=0;\n"
"X-Generator: Translate Toolkit 1.10.0\n"

# (pofilter) isfuzzy: Check if the unit has been marked fuzzy.
#, fuzzy
msgid "Installation..."
msgstr "Instalasi"

# (pofilter) isfuzzy: Check if the unit has been marked fuzzy.
#, fuzzy
msgid "Loading %1"
msgstr "Kesalahan memuatkan %1"

# (pofilter) simplecaps: Different capitalization
# (pofilter) endpunc: Different punctuation at the end
# (pofilter) isfuzzy: Check if the unit has been marked fuzzy.
#, fuzzy
msgid "Select disk for installation:"
msgstr "Instalasi Hard Disk"

# (pofilter) simplecaps: Different capitalization
# (pofilter) endpunc: Different punctuation at the end
# (pofilter) numbers: Different numbers
# (pofilter) isfuzzy: Check if the unit has been marked fuzzy.
# (pofilter) printf: Missing printf variable: %1
#, fuzzy
msgid "Select %1 partition for installation:"
msgstr "Instalasi Hard Disk"

```

Other Information:

* Using [pofilter](http://docs.translatehouse.org/projects/translate-toolkit/en/latest/commands/pofilter.html)
* Checking ID translation


***


 
