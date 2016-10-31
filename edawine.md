### CopyQ

Github Repository: https://github.com/hluk/CopyQ

Translation project page: https://hosted.weblate.org/projects/copyq/

Command used: `pofilter -t doublespacing --language=fr copyq-master-fr.po copyq-master-fr_doublespacing.po`

Output:

    msgid ""
    msgstr ""
    "Project-Id-Version: French (CopyQ)\n"
    "Report-Msgid-Bugs-To: \n"
    "POT-Creation-Date: 2016-10-31 04:42+0200\n"
    "PO-Revision-Date: YEAR-MO-DA HO:MI+ZONE\n"
    "Last-Translator: FULL NAME <EMAIL@ADDRESS>\n"
    "Language-Team: French <https://hosted.weblate.org/projects/copyq/master/fr/>"
    "\n"
    "Language: fr\n"
    "MIME-Version: 1.0\n"
    "Content-Type: text/plain; charset=UTF-8\n"
    "Content-Transfer-Encoding: 8bit\n"
    "Plural-Forms: nplurals=2; plural=n > 1;\n"
    "X-Generator: Weblate 2.9-dev\n"

    # (pofilter) doublespacing: Different use of double spaces
    msgctxt "CommandWidget"
    msgid ""
    "<p>Command to run. Use <b>%1</b> for item text passed as argument and "
    "<b>%2</b> to <b>%9</b> for arguments captured by regular expression (parts "
    "enclosed in parentheses).</p>\n"
    "\n"
    "<p>Use <b>|</b> to chain commands (pass standard output to next command).</p>"
    msgstr ""
    "<p>Exécuter une commande. Utiliser <b>%1</b> du texte de l'élément passé en "
    "argument et  <b>%2</b> à <b>%9</b> des arguments saisies par une expression "
    "régulière (phrases entre parenthèses).</p>↵\n"
    "↵\n"
    "<p>Utiliser <b>|</b>à des commandes de la chaîne (passer la sortie standard "
    "de la commande suivante).</p>"

    # (pofilter) doublespacing: Different use of double spaces
    msgctxt "ConfigurationManager"
    msgid "Break text if it's too long to fit on line."
    msgstr "Diviser le texte s'il est trop longue pour tenir sur une  ligne."

    # (pofilter) doublespacing: Different use of double spaces
    msgctxt "ConfigurationManager"
    msgid "W&rap long text"
    msgstr "Enrouler  un long texte"

    # (pofilter) doublespacing: Different use of double spaces
    #: ../src/ui/configurationmanager.ui:679
    msgctxt "ConfigurationManager"
    msgid "External &editor command (%1 is file to edit):"
    msgstr "Commande de l'&éditeur externe (%1 est le fichier à  modifier) :"

    # (pofilter) doublespacing: Different use of double spaces
    #: ../src/ui/configurationmanager.ui:1263
    msgctxt "ConfigurationManager"
    msgid "Notification distance from left or right screen edge in screen points"
    msgstr ""
    "Notification distante du bord  gauche ou droit de l'écran, la valeur est en "
    "points sur l'écran"

    # (pofilter) doublespacing: Different use of double spaces
    msgctxt "ConfigurationManager"
    msgid "Tab La&yout:"
    msgstr "disposition des  onglets :"

    # (pofilter) doublespacing: Different use of double spaces
    msgctxt "ConfigurationManager"
    msgid "Paste as Plain Text"
    msgstr "Coller en tant que  texte brut"

    # ou affiche
    # (pofilter) doublespacing: Different use of double spaces
    #: ../src/scriptable/commandhelp.cpp:77
    msgctxt "Scriptable"
    msgid "Print clipboard content."
    msgstr "Imprimer  le contenu du presse-papiers."

    # (pofilter) doublespacing: Different use of double spaces
    #: ../src/scriptable/commandhelp.cpp:100
    msgctxt "Scriptable"
    msgid "Copy next item from current tab to clipboard."
    msgstr ""
    "Copiez les élément suivant à partir de  l'onglet actuel dans le presse "
    "papier."

    # (pofilter) doublespacing: Different use of double spaces
    #: ../src/ui/tabdialog.ui:29
    msgctxt "TabDialog"
    msgid ""
    "Tab name must be non-empty and unique.<br />\n"
    "Tab <b>No&amp;tes</b> can be opened using <b>Alt+t</b>.<br />\n"
    "Use <b>/</b> as path separator in tree view tab layout."
    msgstr ""
    "Le nom de l'élément doit être unique et vide<br />\n"
    "Onglet <b>Notes</b> peut être ouvert à l'aide<b> Alt+p</b>.<br />\n"
    "Utilisez <b>/</b>  comme séparateur le chemin dans l'arborescence  de "
    "l'onglet."

Bugs found: 11 (two spaces instead of one)


Command used: `pofilter -t escapes --language=fr copyq-master-fr.po copyq-master-fr_escapes.po`

Output:

    msgid ""
    msgstr ""
    "Project-Id-Version: French (CopyQ)\n"
    "Report-Msgid-Bugs-To: \n"
    "POT-Creation-Date: 2016-10-31 04:42+0200\n"
    "PO-Revision-Date: YEAR-MO-DA HO:MI+ZONE\n"
    "Last-Translator: FULL NAME <EMAIL@ADDRESS>\n"
    "Language-Team: French <https://hosted.weblate.org/projects/copyq/master/fr/>"
    "\n"
    "Language: fr\n"
    "MIME-Version: 1.0\n"
    "Content-Type: text/plain; charset=UTF-8\n"
    "Content-Transfer-Encoding: 8bit\n"
    "Plural-Forms: nplurals=2; plural=n > 1;\n"
    "X-Generator: Weblate 2.9-dev\n"

    # (pofilter) escapes: Escapes in original ('items.<\p>', '<b>\n</b>') don't match escapes in translation ('<p>utiliser<b>\n</b>')
    #: ../src/ui/actiondialog.ui:112
    msgctxt "ActionDialog"
    msgid ""
    "<p>Regular expression for splitting output into multiple items.<\\p>\n"
    "<p>Use <b>\\n"
    "</b> to store each line to separate item.</p>"
    msgstr ""
    "<p>Expression régulière pour séparer la sortie en plusieurs éléments..</p>\n"
    "<p>utiliser<b>\\n"
    "</b> pour sauvegarder chaque ligne à un seul élément.</p>"

Bugs found: 1 (wrong escape)


Command used: `pofilter -t printf --language=fr copyq-master-fr.po copyq-master-fr_printf.po`

Output:

    msgid ""
    msgstr ""
    "Project-Id-Version: French (CopyQ)\n"
    "Report-Msgid-Bugs-To: \n"
    "POT-Creation-Date: 2016-10-31 04:42+0200\n"
    "PO-Revision-Date: YEAR-MO-DA HO:MI+ZONE\n"
    "Last-Translator: FULL NAME <EMAIL@ADDRESS>\n"
    "Language-Team: French <https://hosted.weblate.org/projects/copyq/master/fr/>"
    "\n"
    "Language: fr\n"
    "MIME-Version: 1.0\n"
    "Content-Type: text/plain; charset=UTF-8\n"
    "Content-Transfer-Encoding: 8bit\n"
    "Plural-Forms: nplurals=2; plural=n > 1;\n"
    "X-Generator: Weblate 2.9-dev\n"

    # (pofilter) printf: Different printf variable: %1T
    #: ../plugins/itemfakevim/fakevim/fakevimhandler.cpp:3540
    msgctxt "FakeVim::Internal::FakeVimHandler"
    msgid "%1All"
    msgstr "%1Tout"

    # (pofilter) printf: Missing printf variable: %n, Missing printf variable: %n
    #: ../plugins/itemfakevim/fakevim/fakevimhandler.cpp:5860
    msgctxt "FakeVim::Internal::FakeVimHandler"
    msgid "%n lines moved."
    msgid_plural "%n lines moved."
    msgstr[0] "% n ligne déplacé."
    msgstr[1] "% n lignes déplacés."

    # (pofilter) printf: Missing printf variable: %1
    #: ../plugins/itemfakevim/fakevim/fakevimhandler.cpp:5920
    msgctxt "FakeVim::Internal::FakeVimHandler"
    msgid "File \"%1\" exists (add ! to override)"
    msgstr "Le fichier \"% 1\" existe(ajouter ou remplacer)"

    # (pofilter) printf: Missing printf variable: %1
    #: ../plugins/itemfakevim/fakevim/fakevimhandler.cpp:5934
    msgctxt "FakeVim::Internal::FakeVimHandler"
    msgid "Cannot open file \"%1\" for writing"
    msgstr "Ne peut pas ouvrir le fichier \"% 1\" en écriture"

    # (pofilter) printf: Missing printf variable: %1
    #: ../plugins/itemfakevim/fakevim/fakevimhandler.cpp:5949
    msgctxt "FakeVim::Internal::FakeVimHandler"
    msgid "Cannot open file \"%1\" for reading"
    msgstr "Ne peut pas ouvrir le fichier \"% 1\" en lecture"

    # (pofilter) printf: Missing printf variable: %1
    #: ../plugins/itemfakevim/fakevim/fakevimhandler.cpp:6306
    msgctxt "FakeVim::Internal::FakeVimHandler"
    msgid "Search hit TOP without match for: %1"
    msgstr "La recherche demandé en haut sans correspondance pour: 1%"

    # (pofilter) printf: Different printf variable: %2
    #: ../plugins/itemsync/itemsync.cpp:1409
    msgctxt "ItemSyncLoader"
    msgid "Failed to synchronize tab \"%1\" with directory \"%2\"!"
    msgstr "Impossible de synchroniser l'onglet \"% 1\" avec le répertoire \"%2\" !"

    # (pofilter) printf: Missing printf variable: %1
    #: ../src/scriptable/commandhelp.cpp:134
    msgctxt "Scriptable"
    msgid ""
    "\n"
    "Run PROGRAM on item text in the rows.\n"
    "Use %1 in PROGRAM to pass text as argument."
    msgstr ""
    "\n"
    "Exécuter le texte saisie dans ces lignes.Utilisez le % 1 du programme pour "
    "passer le texte comme paramètre."

Bugs found: 8 (different printf variable in translation)


Command used: `pofilter -t newlines --language=fr copyq-master-fr.po copyq-master-fr_newlines.po`

Output:

    msgid ""
    msgstr ""
    "Project-Id-Version: French (CopyQ)\n"
    "Report-Msgid-Bugs-To: \n"
    "POT-Creation-Date: 2016-10-31 04:42+0200\n"
    "PO-Revision-Date: YEAR-MO-DA HO:MI+ZONE\n"
    "Last-Translator: FULL NAME <EMAIL@ADDRESS>\n"
    "Language-Team: French <https://hosted.weblate.org/projects/copyq/master/fr/>"
    "\n"
    "Language: fr\n"
    "MIME-Version: 1.0\n"
    "Content-Type: text/plain; charset=UTF-8\n"
    "Content-Transfer-Encoding: 8bit\n"
    "Plural-Forms: nplurals=2; plural=n > 1;\n"
    "X-Generator: Weblate 2.9-dev\n"

    # (pofilter) newlines: Different line endings
    #: ../src/gui/mainwindow.cpp:2320
    msgctxt ""
    "MainWindow\n"
    "Tray menu clipboard item format"
    msgid "&Clipboard: %1"
    msgstr ""
    "&Presse-papier:\n"
    "%1"

    # (pofilter) newlines: Different line endings
    #: ../src/scriptable/commandhelp.cpp:85
    msgctxt "Scriptable"
    msgid ""
    "Paste clipboard to current window\n"
    "(may not work with some applications)."
    msgstr ""
    "Colle le contenu du presse-papiers dans la fenêtre active (peut ne pas "
    "fonctionner avec certaines applications)."

    # (pofilter) newlines: Different line endings
    #: ../src/scriptable/commandhelp.cpp:134
    msgctxt "Scriptable"
    msgid ""
    "\n"
    "Run PROGRAM on item text in the rows.\n"
    "Use %1 in PROGRAM to pass text as argument."
    msgstr ""
    "\n"
    "Exécuter le texte saisie dans ces lignes.Utilisez le % 1 du programme pour "
    "passer le texte comme paramètre."

    # (pofilter) newlines: Different line endings
    #: ../src/scriptable/commandhelp.cpp:147
    msgctxt "Scriptable"
    msgid ""
    "Run command on tab with given name.\n"
    "Tab is created if it doesn't exist.\n"
    "Default is the first tab."
    msgstr ""
    "Exécutez la commande dans l'onglet avec le nom donné.L'onglet est créé s'il "
    "n'existe pas.\n"
    "Původní volba je první záložka."

    # (pofilter) newlines: Different line endings
    #: ../src/scriptable/commandhelp.cpp:178
    msgctxt "Scriptable"
    msgid ""
    "\n"
    "Evaluate ECMAScript program.\n"
    "Arguments are accessible using with \"arguments(0..N)\"."
    msgstr ""
    "\n"
    "Exécute le programme dans ECMAScript.Les arguments sont accessibles à l'aide "
    "des «arguments (0 .. N)\"."

Bugs found: 5 (different or missing line endings)


Total bugs found: 25

Status: [Commit done](https://github.com/hluk/CopyQ/commit/732ed8e047be0dd660fc323612a523c534177bff)


### Find 1 more bug

I have created a simple Python3 script (not_french.py) that checks if a French language .po file contains other languages by comparing with a list of alphabets not used in French language. Because of how the script works, it cannot detect if the translation contains English language.

How to run: download the script and run by typing `python3 not_french.py [your_fr-.po_file]`