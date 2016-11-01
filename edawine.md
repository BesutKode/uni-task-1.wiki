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

I have created a simple Python3 script (not_french.py) that checks if a French language .po/.ts/other translation file contains other languages by comparing with a list of alphabets not used in French language. Because of how the script works, it cannot detect if the translation contains English language.

How to run: download the script and run by typing `python3 not_french.py [your_fr_translation_file]`

Example: (using copyq-master-fr.ts)

Found not French alphabet: á in line 501 , in sentence:         <translation type="obsolete">Přesunout do &amp;schránky</translation>

    Found not French alphabet: á in line 518 , in sentence:         <translation type="obsolete">&amp;Editovat poznámky</translation>

    Found not French alphabet: á in line 530 , in sentence:         <translation type="obsolete">&amp;Další do schránky</translation>

    Found not French alphabet: á in line 534 , in sentence:         <translation type="obsolete">&amp;Předchozí do schránky</translation>

    Found not French alphabet: á in line 538 , in sentence:         <translation type="obsolete">Hledám %p%...</translation>

    Found not French alphabet: ř in line 616 , in sentence:         <translation type="obsolete">Nelze se připojit k serveru!</translation>

    Found not French alphabet: á in line 631 , in sentence:         <translation type="obsolete">Správce schránky zhavaroval!</translation>

    Found not French alphabet: á in line 635 , in sentence:         <translation type="obsolete">Správce schránky: Spouštění</translation>

    Found not French alphabet: á in line 639 , in sentence:         <translation type="obsolete">Správce schránky: Spuštěn</translation>

    Found not French alphabet: á in line 643 , in sentence:         <translation type="obsolete">Správce schránky:</translation>

    Found not French alphabet: á in line 693 , in sentence:         <translation type="obsolete">Špatná syntax příkazu. Použij -h pro nápovědu.

    Found not French alphabet: í in line 908 , in sentence:         <translation type="obsolete">Povolit tento příkaz</translation>

    Found not French alphabet: á in line 926 , in sentence:         <translation type="obsolete">&lt;p&gt;Neukládej prvek do historie a neaplikuj následující příkazy.&lt;/p&gt;</translation>

    Found not French alphabet: á in line 988 , in sentence:         <translation type="obsolete">Ikona zobrazená v menu</translation>

    Found not French alphabet: á in line 992 , in sentence:         <translation type="obsolete">P&amp;rocházet</translation>

    Found not French alphabet: í in line 1048 , in sentence:         <translation type="obsolete">&amp;Skrýt hlavní okno</translation>

    Found not French alphabet: í in line 1198 , in sentence:         <translation type="obsolete">Otevřít soubor s ikonou</translation>

    Found not French alphabet: á in line 1202 , in sentence:         <translation type="obsolete">Obrázky (*.png *.jpg *.jpeg *.bmp *.ico *.svg)</translation>

    Found not French alphabet: á in line 1346 , in sentence:         <translation type="obsolete">Vyhledávaný výraz je &quot;prvek&quot;.</translation>

    Found not French alphabet: á in line 1793 , in sentence:         <translation type="obsolete">&amp;Schránka</translation>

    Found not French alphabet: á in line 1805 , in sentence:         <translation type="obsolete">schránka do historie (&amp;1)</translation>

    Found not French alphabet: á in line 1809 , in sentence:         <translation type="obsolete">schránka do označení kurzoru (&amp;2)</translation>

    Found not French alphabet: č in line 1813 , in sentence:         <translation type="obsolete">označení kurzoru do historie (&amp;3)</translation>

    Found not French alphabet: á in line 1817 , in sentence:         <translation type="obsolete">označení kurzoru do schránky (&amp;4)</translation>

    Found not French alphabet: á in line 1831 , in sentence:         <translation type="obsolete">Zkopírovat označení kurzoru do schránky</translation>

    Found not French alphabet: á in line 1835 , in sentence:         <translation type="obsolete">Uložit označení kurzoru do schránky</translation>

    Found not French alphabet: á in line 1839 , in sentence:         <translation type="obsolete">Zkopírovat označení kurzoru do schránky</translation>

    Found not French alphabet: á in line 1859 , in sentence:         <translation type="obsolete">&amp;Umístění záložek:</translation>

    Found not French alphabet: á in line 1940 , in sentence:         <translation type="obsolete">Nezaškrtnuto pro klávesu Enter pro uložení editovaného prvku a Ctrl+Enter pro vytvoření nového řádku.

    Found not French alphabet: í in line 1942 , in sentence: Pozn.: Editované prvky mohou být uloženy pomocí Ctrl+S nebo F2 bez ohledu na tuto volbu.</translation>

    Found not French alphabet: á in line 2082 , in sentence:         <translation type="obsolete">Formát k zobrazení pro vybraný prvek v historii je možné změnit stiskem &lt;b&gt;Ctrl+Vlevo&lt;/b&gt; nebo &lt;b&gt;Ctrl+Vpravo&lt;/b&gt;. Zde lze měnit priorita formátů k zobrazení přesunutím záložek.</translation>

    Found not French alphabet: ě in line 2086 , in sentence:         <translation type="obsolete">Změna priority zobrazení:</translation>

    Found not French alphabet: ů in line 2106 , in sentence:         <translation type="obsolete">Dolů [Ctrl+Dolů]</translation>

    Found not French alphabet: á in line 2115 , in sentence:         <translation type="obsolete">&lt;html&gt;&lt;head/&gt;&lt;body&gt;&lt;b&gt;Pozn.:&lt;/b&gt; Některé klávesové kombinace nemusí fungovat.&lt;/body&gt;&lt;/html&gt;</translation>

    Found not French alphabet: á in line 2119 , in sentence:         <translation type="obsolete">&lt;html&gt;&lt;head/&gt;&lt;body&gt;Tyto systémové klávesové zkratky fungují i když okno nemí aktivní.&lt;/body&gt;&lt;/html&gt;</translation>

    Found not French alphabet: á in line 2123 , in sentence:         <translation type="obsolete">Formát k zobrazení pro vybraný prvek v historii je možné změnit stiskem &lt;b&gt;Ctrl+Vlevo&lt;/b&gt; nebo &lt;b&gt;Ctrl+Vpravo&lt;/b&gt;. Zde lze měnit priorita formátů k zobrazení přesunutím prvků.</translation>

    Found not French alphabet: í in line 2127 , in sentence:         <translation type="obsolete">&amp;Zobraz/skryj hlavní okno</translation>

    Found not French alphabet: š in line 2131 , in sentence:         <translation type="obsolete">Zobraz &amp;menu z lišty</translation>

    Found not French alphabet: á in line 2135 , in sentence:         <translation type="obsolete">Klávesová zkratka pro zobrazení menu z lišty</translation>

    Found not French alphabet: í in line 2139 , in sentence:         <translation type="obsolete">Edituj &amp;první prvek</translation>

    Found not French alphabet: ý in line 2143 , in sentence:         <translation type="obsolete">Edituj &amp;druhý prvek</translation>

    Found not French alphabet: í in line 2147 , in sentence:         <translation type="obsolete">Zobraz dialog &amp;akcí</translation>

    Found not French alphabet: ř in line 2151 , in sentence:         <translation type="obsolete">&amp;Vytvoř nový prvek</translation>

    Found not French alphabet: á in line 2155 , in sentence:         <translation type="obsolete">&amp;Edituj schránku</translation>

    Found not French alphabet: á in line 2164 , in sentence:         <translation type="obsolete">Klávesová zkratka pro editaci obsahu schránky</translation>

    Found not French alphabet: á in line 2168 , in sentence:         <translation type="obsolete">Klávesová zkratka pro editaci prvního prvku</translation>

    Found not French alphabet: í in line 2182 , in sentence:         <translation type="obsolete">V&amp;yšší</translation>

    Found not French alphabet: í in line 2186 , in sentence:         <translation type="obsolete">&amp;Nižší</translation>

    Found not French alphabet: á in line 2190 , in sentence:         <translation type="obsolete">Interval v sekundách pro zobrazení zprávy:</translation>

    Found not French alphabet: á in line 2568 , in sentence:         <translation type="obsolete">Interval v sekundách pro zobrazení zprávy pro kopírovaní prvku (pouze  pokud je zavřené hlavní okno).

    Found not French alphabet: í in line 2570 , in sentence: Nastav na 0 pro vypnutí.</translation>

    Found not French alphabet: á in line 2574 , in sentence:         <translation type="obsolete">Aplikace se spustí s prázdnou první záložkou.</translation>

    Found not French alphabet: á in line 2578 , in sentence:         <translation type="obsolete">Odstranit prvky z první záložky při ukončení</translation>

    Found not French alphabet: á in line 2640 , in sentence:         <translation type="obsolete">Vytvoří nový příkaz nebo přidá existující ukázkový příkaz.</translation>

    Found not French alphabet: í in line 2644 , in sentence:         <translation type="obsolete">Přidej příkaz [+]</translation>

    Found not French alphabet: á in line 2648 , in sentence:         <translation type="obsolete">Klávesová zkratka pro skrytí hlavního okna</translation>

    Found not French alphabet: á in line 2652 , in sentence:         <translation type="obsolete">Klávesová zkratka pro vložení druhého prvku do schránky</translation>

    Found not French alphabet: á in line 2656 , in sentence:         <translation type="obsolete">Klávesová zkratka pro zobrazení dialogu akcí</translation>

    Found not French alphabet: á in line 2660 , in sentence:         <translation type="obsolete">Klávesová zkratka pro vytvoření nového prvku</translation>

    Found not French alphabet: í in line 2664 , in sentence:         <translation type="obsolete">&amp;Kopíruj další prvek</translation>

    Found not French alphabet: á in line 2668 , in sentence:         <translation type="obsolete">Kopíruj další prvek z vybrané záložky do schránky</translation>

    Found not French alphabet: í in line 2672 , in sentence:         <translation type="obsolete">K&amp;opíruj předchozí prvek</translation>

    Found not French alphabet: á in line 2676 , in sentence:         <translation type="obsolete">Kopíruj předchozí prvek z vybrané záložky do schránky</translation>

    Found not French alphabet: ý in line 2680 , in sentence:         <translation type="obsolete">&amp;Vlož jako prostý text</translation>

    Found not French alphabet: á in line 2684 , in sentence:         <translation type="obsolete">Vlož obsah schránky jako prostý text (t.j. bez formátování).</translation>

    Found not French alphabet: á in line 2692 , in sentence:         <translation type="obsolete">Přechodně zakaž ukládání obsahu schránky do historie.</translation>

    Found not French alphabet: á in line 2700 , in sentence:         <translation type="obsolete">Povol ukládání obsahu schránky do historie.</translation>

    Found not French alphabet: á in line 2708 , in sentence:         <translation type="obsolete">Vložit aktuální obsah schránky a zkopírovat další prvek do schránky.</translation>

    Found not French alphabet: á in line 2716 , in sentence:         <translation type="obsolete">Vložit aktuální obsah schránky a zkopírovat předchozí prvek do schránky.</translation>

    Found not French alphabet: í in line 2725 , in sentence:         <translation type="obsolete">Pozadí:</translation>

    Found not French alphabet: č in line 2729 , in sentence:         <translation type="obsolete">Obyčejné (&amp;1)</translation>

    Found not French alphabet: í in line 2749 , in sentence:         <translation type="obsolete">Písmo:</translation>

    Found not French alphabet: č in line 2753 , in sentence:         <translation type="obsolete">&amp;Obyčejné</translation>

    Found not French alphabet: Č in line 2765 , in sentence:         <translation type="obsolete">Čí&amp;slo</translation>

    Found not French alphabet: í in line 2769 , in sentence:         <translation type="obsolete">Popředí:</translation>

    Found not French alphabet: č in line 2773 , in sentence:         <translation type="obsolete">Obyčejné (&amp;2)</translation>

    Found not French alphabet: Č in line 2789 , in sentence:         <translation type="obsolete">Číslo (1&amp;0)</translation>

    Found not French alphabet: č in line 2793 , in sentence:         <translation type="obsolete">Zobraz čís&amp;lo</translation>

    Found not French alphabet: í in line 2797 , in sentence:         <translation type="obsolete">Zobraz posuvníky</translation>

    Found not French alphabet: í in line 2801 , in sentence:         <translation type="obsolete">P&amp;osuvníky</translation>

    Found not French alphabet: í in line 2805 , in sentence:         <translation type="obsolete">Použij ikony z prostředí, pokud je to možné.</translation>

    Found not French alphabet: č in line 2817 , in sentence:         <translation type="obsolete">N&amp;ačíst</translation>

    Found not French alphabet: ž in line 2821 , in sentence:         <translation type="obsolete">&amp;Uložit</translation>

    Found not French alphabet: á in line 2829 , in sentence:         <translation type="obsolete">Náhled:</translation>

    Found not French alphabet: á in line 2833 , in sentence:         <translation type="obsolete">Nelze uložit záložku &quot;%1&quot; do &quot;%2&quot; (&quot;%3&quot;)!</translation>

    Found not French alphabet: á in line 2837 , in sentence:         <translation type="obsolete">Vyhledávaný výraz je &quot;prvek&quot;.</translation>

    Found not French alphabet: í in line 2848 , in sentence:         <translation type="obsolete">Vyber prvek/prvky a přesuň je pomocí

    Found not French alphabet: ů in line 2849 , in sentence: Ctrl+Nahoru nebo CTRL+Dolů.</translation>

    Found not French alphabet: á in line 2853 , in sentence:         <translation type="obsolete">Odstraň prvek pomocí klávesy Delete.</translation>

    Found not French alphabet: á in line 2857 , in sentence:         <translation type="obsolete">Ukázkový prvek %1</translation>

    Found not French alphabet: á in line 2865 , in sentence:         <translation type="obsolete">Nelze vytvořit adresář pro nastavení &quot;%1&quot;!</translation>

    Found not French alphabet: š in line 3034 , in sentence:         <translation type="obsolete">Zašifrovat (vyžaduje GnuPG)</translation>

    Found not French alphabet: í in line 3080 , in sentence:         <translation type="obsolete">&lt;nepojmenovaný příkaz&gt;</translation>

    Found not French alphabet: í in line 3084 , in sentence:         <translation type="obsolete">Otevřít soubor s tématem</translation>

    Found not French alphabet: ž in line 3088 , in sentence:         <translation type="obsolete">Uložit soubor s tématem</translation>

    Found not French alphabet: á in line 3095 , in sentence:         <translation type="obsolete">&lt;p&gt;&lt;i&gt;Nenalezen žádný doplněk pro formáty tohoto prvku (%1).&lt;/i&gt;&lt;/p&gt;</translation>

    Found not French alphabet: í in line 3217 , in sentence:         <translation>Nelze otevřít soubor %1! {1?}</translation>

    Found not French alphabet: ž in line 3464 , in sentence:         <translation type="obsolete">&amp;Uložit prvek</translation>

    Found not French alphabet: ě in line 3468 , in sentence:         <translation type="obsolete">Stornovat změny</translation>

    Found not French alphabet: á in line 3706 , in sentence:         <translation type="obsolete">&amp;Obrázkové prvky</translation>

    Found not French alphabet: á in line 3807 , in sentence:         <translation type="obsolete">Vytvoří nový příkaz nebo přidá existující ukázkový příkaz.</translation>

    Found not French alphabet: á in line 4059 , in sentence:         <translation type="obsolete">Zobrazení webových stránek.</translation>

    Found not French alphabet: Á in line 4092 , in sentence:         <translation type="obsolete">&lt;PRÁZDNÝ&gt;</translation>

    Found not French alphabet: Á in line 4097 , in sentence:         <translation type="obsolete">&lt;OBRÁZEK&gt;</translation>

    Found not French alphabet: Á in line 4107 , in sentence:         <translation type="obsolete">&lt;PRÁZDNÉ&gt;</translation>

    Found not French alphabet: ý in line 4126 , in sentence:         <translation type="obsolete">&amp;Nový prvek</translation>

    Found not French alphabet: á in line 4130 , in sentence:         <translation type="obsolete">&amp;Importovat záložku...</translation>

    Found not French alphabet: á in line 4134 , in sentence:         <translation type="obsolete">&amp;Exportovat záložku...</translation>

    Found not French alphabet: í in line 4147 , in sentence:         <translation type="obsolete">&amp;Nastavení</translation>

    Found not French alphabet: á in line 4151 , in sentence:         <translation type="obsolete">Zobrazit &amp;obsah schránky</translation>

    Found not French alphabet: č in line 4155 , in sentence:         <translation type="obsolete">&amp;Ukončit</translation>

    Found not French alphabet: á in line 4164 , in sentence:         <translation type="obsolete">&amp;Uspořádat vybrané prvky</translation>

    Found not French alphabet: á in line 4168 , in sentence:         <translation type="obsolete">&amp;Obrátit pořadí vybraných prvků</translation>

    Found not French alphabet: ž in line 4172 , in sentence:         <translation type="obsolete">&amp;Vložit prvky</translation>

    Found not French alphabet: í in line 4176 , in sentence:         <translation type="obsolete">&amp;Kopírovat vybrané prvky</translation>

    Found not French alphabet: á in line 4194 , in sentence:         <translation type="obsolete">&amp;Přejmenovat záložku</translation>

    Found not French alphabet: á in line 4198 , in sentence:         <translation type="obsolete">&amp;Odebrat záložku</translation>

    Found not French alphabet: á in line 4267 , in sentence:         <translation type="obsolete">&amp;Přejmenovat záložku</translation>

    Found not French alphabet: á in line 4271 , in sentence:         <translation type="obsolete">&amp;Odebrat záložku</translation>

    Found not French alphabet: ř in line 4284 , in sentence:         <translation type="obsolete">Přejmenovat &amp;skupinu &quot;%1&quot;</translation>

    Found not French alphabet: á in line 4288 , in sentence:         <translation type="obsolete">&amp;Přejmenovat záložku &quot;%1&quot;</translation>

    Found not French alphabet: á in line 4292 , in sentence:         <translation type="obsolete">&amp;Odebrat záložku &quot;%1&quot;</translation>

    Found not French alphabet: í in line 4312 , in sentence:         <translation type="obsolete">Příkaz: &quot;%1&quot;</translation>

    Found not French alphabet: á in line 4338 , in sentence:         <translation type="obsolete">&amp;Přejmenovat záložku &quot;%1&quot;</translation>

    Found not French alphabet: á in line 4342 , in sentence:         <translation type="obsolete">&amp;Odebrat záložku &quot;%1&quot;</translation>

    Found not French alphabet: Á in line 4346 , in sentence:         <translation type="obsolete">&lt;OBRÁZEK&gt;</translation>

    Found not French alphabet: á in line 4355 , in sentence:         <translation type="obsolete">Schránka:

    Found not French alphabet: á in line 4360 , in sentence:         <translation type="obsolete">Schránka</translation>

    Found not French alphabet: ž in line 4394 , in sentence:         <translation type="obsolete">Nelze uložit soubor &quot;%1&quot;!</translation>

    Found not French alphabet: í in line 4403 , in sentence:         <translation type="obsolete">Nelze otevřít soubor &quot;%1&quot;!</translation>

    Found not French alphabet: á in line 4482 , in sentence:         <translation type="obsolete">Povol zobrazení a uložení tohoto obsahu ze schránky</translation>

    Found not French alphabet: á in line 4567 , in sentence:         <translation type="obsolete">CopyQ varování: %1

    Found not French alphabet: á in line 4594 , in sentence:             <numerusform>&quot;%1&quot; (%n řádek)</numerusform>

    Found not French alphabet: á in line 4595 , in sentence:             <numerusform>&quot;%1&quot; (%n řádky)</numerusform>

    Found not French alphabet: á in line 4655 , in sentence:         <translation type="obsolete">Soubor s historii schránky je poškozený!</translation>

    Found not French alphabet: á in line 4688 , in sentence:         <translation type="obsolete">Žádná rozšíření nebyla načtena!</translation>

    Found not French alphabet: á in line 4707 , in sentence:         <translation type="obsolete">Soubor s prvky &quot;%1&quot; je poškozený nebo chybí některé zásuvné moduly!</translation>

    Found not French alphabet: á in line 5289 , in sentence: Původní volba je první záložka.</translation>

    Found not French alphabet: í in line 5429 , in sentence:         <translation type="obsolete">Spustí testy.</translation>

    Found not French alphabet: Á in line 5458 , in sentence:         <translation type="obsolete">  - Změna prvního řádku (ŘÁDEK je 0) také změní schránku.</translation>

    Found not French alphabet: ě in line 5524 , in sentence:         <translation type="obsolete">Pro modifikaci nastavení musí být prvně uzavřen dialog nastavení CopyQ!</translation>

Confirmation

By inserting this line into the Google Translate website `Found not French alphabet: ě in line 5524 , in sentence:         <translation type="obsolete">Pro modifikaci nastavení musí být prvně uzavřen dialog nastavení CopyQ!</translation>`, Google Translate recognize it as a sentence in Czech language for "To modify settings must first be closed settings dialog".
