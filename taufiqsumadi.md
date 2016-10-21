Github Project : [Debian Edu Documentation](https://anonscm.debian.org/git/debian-edu/debian-edu-doc.git)

Translation Project Page : https://hosted.weblate.org/projects/debian-edu-documentation/debian-edu-itil/

Bug Description : missing left curly-brace: }}

Command : `dennis-cmd lint --errorsonly *`

Output:

```
>>> Working on: /root/Desktop/debian-edu-doc/documentation/debian-edu-itil/debian-edu-itil-manual.nb.po
E103: missing left curly-brace: }}
8816:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
8817:msgid "{{attachment:graphics22.png}}"
8818:msgstr "{{attachment:graphics22.png}}"

E103: missing left curly-brace: }}
8834:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
8835:msgid "{{attachment:graphics23.png}}"
8836:msgstr "{{attachment:graphics23.png}}"

E103: missing left curly-brace: }}
8868:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
8869:msgid "{{attachment:graphics24.png}}"
8870:msgstr "{{attachment:graphics24.png}}"

E103: missing left curly-brace: }}
8891:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
8892:msgid "{{attachment:graphics25.png}}"
8893:msgstr "{{attachment:graphics25.png}}"

E103: missing left curly-brace: }}
8915:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
8916:msgid "{{attachment:graphics26.png}}"
8917:msgstr "{{attachment:graphics26.png}}"

E103: missing left curly-brace: }}
8932:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
8933:msgid "{{attachment:graphics27.png}}"
8934:msgstr "{{attachment:graphics27.png}}"

E103: missing left curly-brace: }}
8948:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
8949:msgid "{{attachment:graphics28.png}}"
8950:msgstr "{{attachment:graphics28.png}}"

E103: missing left curly-brace: }}
8977:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
8978:msgid "{{attachment:graphics29.png}}"
8979:msgstr "{{attachment:graphics29.png}}"

E103: missing left curly-brace: }}
8999:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
9000:msgid "{{attachment:graphics30.png}}"
9001:msgstr "{{attachment:graphics30.png}}"

E103: missing left curly-brace: }}
9013:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
9014:msgid "{{attachment:graphics31.png}}"
9015:msgstr "{{attachment:graphics31.png}}"

E103: missing left curly-brace: }}
9352:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
9353:msgid "{{attachment:graphics35.png}}"
9354:msgstr "{{attachment:graphics35.png}}"

E103: missing left curly-brace: }}
9382:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
9383:msgid "{{attachment:graphics37.png}}"
9384:msgstr "{{attachment:graphics37.png}}"

E103: missing left curly-brace: }}
9406:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
9407:msgid "{{attachment:graphics38.png}}"
9408:msgstr "{{attachment:graphics38.png}}"

E103: missing left curly-brace: }}
9652:#. type: Content of: <article><section><section><itemizedlist><listitem><para>
9653:msgid "{{attachment:graphics42.png}}"
9654:msgstr "{{attachment:graphics42.png}}"

E103: missing left curly-brace: }}
9664:#. type: Content of: <article><section><section><itemizedlist><listitem><para>
9665:msgid "{{attachment:graphics43.png}}"
9666:msgstr "{{attachment:graphics43.png}}"

E103: missing left curly-brace: }}
9899:#. type: Content of: <article><section><section><itemizedlist><listitem><para>
9900:msgid "{{attachment:graphics47.png}}"
9901:msgstr "{{attachment:graphics47.png}}"

E103: missing left curly-brace: }}
10484:#. type: Content of: <article><section><section><section><itemizedlist><listitem><para>
10485:msgid "{{attachment:bilder51.png}}"
10486:msgstr "{{attachment:bilder51.png}}"

Totals
  Errors:      17

Final totals
  Number of files examined:              2
  Total number of files with errors:     1
  Total number of errors:               17

Errors  Filename
    17  documentation (debian-edu-itil-manual.nb.po)
```

Other Information:

* Using [Dennis](https://github.com/willkg/dennis)

***

Github Project : [Debian Edu Documentation](https://anonscm.debian.org/git/debian-edu/debian-edu-doc.git)

Translation Project Page : https://hosted.weblate.org/projects/debian-edu-documentation/debian-edu-jessie/

Bug Description : invalid variables: {rang}

Command : `dennis-cmd lint --errorsonly *`

Output:

```
>>> Working on: /root/Desktop/debian-edu-doc/documentation/debian-edu-jessie/debian-edu-jessie-manual.fr.po
E201: invalid variables: {rang}
7675:#. type: CDATA
7676:#, no-wrap
7677:msgid ""
7678:"#!/bin/bash\n"
7679:" # Randomise the server list contained in MY_SERVER_LIST parameter\n"
7680:" TMP_LIST=\"\"\n"
7681:" SHUFFLED_LIST=\"\"\n"
7682:" for i in $MY_SERVER_LIST; do\n"
7683:"     rank=$RANDOM\n"
7684:"     let \"rank %= 100\"\n"
7685:"     TMP_LIST=\"$TMP_LIST\\n${rank}_$i\"\n"
7686:" done\n"
7687:" TMP_LIST=$(echo -e $TMP_LIST | sort)\n"
7688:" for i in $TMP_LIST; do\n"
7689:"     SHUFFLED_LIST=\"$SHUFFLED_LIST $(echo $i | cut -d_ -f2)\"\n"
7690:" done\n"
7691:" echo $SHUFFLED_LIST"
7692:msgstr ""
7693:"#!/bin/bash\n"
7694:"# Mélanger les éléments de la liste des serveurs contenue dans le paramètre MY_SERVER_LIST\n"
7695:"LISTE_TMP=\"\"\n"
7696:"LISTE_MELANGE=\"\"\n"
7697:"for i in $MY_SERVER_LIST; do\n"
7698:"    rang=$RANDOM\n"
7699:"    let \"rang %= 100\"\n"
7700:"    LISTE_TMP=\"$LISTE_TMP\\n${rang}_$i\"\n"
7701:"done\n"
7702:"LISTE_TMP=$(echo -e $LISTE_TMP | sort)\n"
7703:"for i in $LISTE_TMP; do\n"
7704:"    LISTE_MELANGE=\"$LISTE_MELANGE $(echo $i | cut -d_ -f2)\"\n"
7705:"done\n"
7706:"echo $LISTE_MELANGE"

Totals
  Errors:       1

Final totals
  Number of files examined:              9
  Total number of files with errors:     1
  Total number of errors:                1

Errors  Filename
     1  documentation (debian-edu-jessie-manual.fr.po)
```

Other Information:

* Using [Dennis](https://github.com/willkg/dennis)

***

Github Project : [Debian Edu Documentation](https://anonscm.debian.org/git/debian-edu/debian-edu-doc.git)

Translation Project Page : https://hosted.weblate.org/projects/debian-edu-documentation/debian-edu-wheezy/

Bug Description : invalid variables: {rang}

Command : `dennis-cmd lint --errorsonly *`

Output:

```
>>> Working on: /root/Desktop/debian-edu-doc/documentation/debian-edu-wheezy/debian-edu-wheezy-manual.fr.po
E201: invalid variables: {rang}
7259:#. type: CDATA
7260:#, no-wrap
7261:msgid ""
7262:"#!/bin/bash\n"
7263:" # Randomise the server list contained in MY_SERVER_LIST parameter\n"
7264:" TMP_LIST=\"\"\n"
7265:" SHUFFLED_LIST=\"\"\n"
7266:" for i in $MY_SERVER_LIST; do\n"
7267:"     rank=$RANDOM\n"
7268:"     let \"rank %= 100\"\n"
7269:"     TMP_LIST=\"$TMP_LIST\\n${rank}_$i\"\n"
7270:" done\n"
7271:" TMP_LIST=$(echo -e $TMP_LIST | sort)\n"
7272:" for i in $TMP_LIST; do\n"
7273:"     SHUFFLED_LIST=\"$SHUFFLED_LIST $(echo $i | cut -d_ -f2)\"\n"
7274:" done\n"
7275:" echo $SHUFFLED_LIST"
7276:msgstr ""
7277:"#!/bin/bash\n"
7278:"# Mélanger les éléments de la liste des serveurs contenue dans le paramètre MY_SERVER_LIST\n"
7279:"LISTE_TMP=\"\"\n"
7280:"LISTE_MELANGE=\"\"\n"
7281:"for i in $MY_SERVER_LIST; do\n"
7282:"    rang=$RANDOM\n"
7283:"    let \"rang %= 100\"\n"
7284:"    LISTE_TMP=\"$LISTE_TMP\\n${rang}_$i\"\n"
7285:"done\n"
7286:"LISTE_TMP=$(echo -e $LISTE_TMP | sort)\n"
7287:"for i in $LISTE_TMP; do\n"
7288:"    LISTE_MELANGE=\"$LISTE_MELANGE $(echo $i | cut -d_ -f2)\"\n"
7289:"done\n"
7290:"echo $LISTE_MELANGE"

Totals
  Errors:       1

Final totals
  Number of files examined:              8
  Total number of files with errors:     1
  Total number of errors:                1

Errors  Filename
     1  documentation (debian-edu-wheezy-manual.fr.po)

```

Other Information:

* Using [Dennis](https://github.com/willkg/dennis)