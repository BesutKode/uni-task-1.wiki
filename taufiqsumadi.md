Github Project : [Debian Edu Documentation](https://anonscm.debian.org/git/debian-edu/debian-edu-doc.git)

Translation Project Page : https://hosted.weblate.org/projects/debian-edu-documentation/debian-edu-jessie/

Bug Description : invalid variables.

Command : `dennis-cmd lint --errorsonly`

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

Bug Description : Invalid Variables.

Command : `dennis-cmd lint --errorsonly`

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

***

Github Project : [Debian Handbook](https://anonscm.debian.org/git/debian-handbook/debian-handbook.git)

Translation Project Page : https://hosted.weblate.org/projects/debian-handbook/

Bug Description : invalid variables

Command : `dennis-cmd lint --errorsonly`

Output:

```
>>> Working on: /root/Desktop/debian-handbook/de-DE/14_security.po

E201: invalid variables: {paranoid,server,arbeitsplatzrechner}
457:msgid "A system event is always signaled unless a rule in one of the <filename>/etc/logcheck/ignore.d.{paranoid,server,workstation}/</filename> directories states the event should be ignored. Of course, the only directories taken into account are those corresponding to verbosity levels equal or greater than the selected operation mode."
458:msgstr "Ein Systemvorfall wird immer angezeigt, es sei denn, eine Regel in einem der Verzeichnisse des Typs <filename>/etc/logcheck/ignore.d.{paranoid,server,arbeitsplatzrechner}/</filename> bestimmt, dass der Vorfall ignoriert werden soll. Es werden natürlich nur die Verzeichnisse berücksichtigt, deren Ausführlichkeitsgrad gleich dem oder höher als der ausgewählte Betriebsmodus ist."

>>> Working on: /root/Desktop/debian-handbook/es-ES/09_unix-services.po

E201: invalid variables: {<replaceable>atributo</replaceable>}
1844:msgid "<literal>ATTR{<replaceable>attribute</replaceable>}</literal>: file contents of the <replaceable>attribute</replaceable> file in the <filename>/sys/<replaceable>$devpath</replaceable>/</filename> directory of the device. This is where you find the MAC address and other bus specific identifiers;"
1845:msgstr "<literal>ATTR{<replaceable>atributo</replaceable>}</literal>: el contenido del archivo <replaceable>attribute</replaceable> en el directorio <filename>/sys/<replaceable>ruta_de_dispositivo</replaceable>/</filename> del dispositivo. Aquí es donde encontrará la dirección MAC y otros identificadores específicos del canal;"

E201: invalid variables: {<replaceable>atributos</replaceable>}
1847:msgid "<literal>KERNELS</literal>, <literal>SUBSYSTEMS</literal> and <literal>ATTRS{<replaceable>attributes</replaceable>}</literal> are variations that will try to match the different options on one of the parent devices of the current device;"
1848:msgstr "<literal>KERNELS</literal>, <literal>SUBSYSTEMS</literal> y <literal>ATTRS{<replaceable>atributos</replaceable>}</literal> son variaciones que intentarán coincidir las diferentes opciones en alguno de los dispositivos padre del dispositivo actual;"

E201: invalid variables: {<replaceable>atributo</replaceable>}
1886:msgid "<literal>$attr{<replaceable>attribute</replaceable>}</literal> or <literal>%s{<replaceable>attribute</replaceable>}</literal>: equivalent to <literal>ATTRS{<replaceable>attribute</replaceable>}</literal>;"
1887:msgstr "<literal>$attr{<replaceable>atributo</replaceable>}</literal> o <literal>%s{<replaceable>atributo</replaceable>}</literal>: equivalentes a <literal>ATTRS{<replaceable>atributo</replaceable>}</literal>;"

>>> Working on: /root/Desktop/debian-handbook/fr-FR/06_apt.po
E201: invalid variables: {gz,bz2,xz}
53:msgid "APT needs to be given a “list of package sources”: the file <filename>/etc/apt/sources.list</filename> will list the different repositories (or “sources”) that publish Debian packages. APT will then import the list of packages published by each of these sources. This operation is achieved by downloading <filename>Packages.xz</filename> or a variant using a different compression method (such as <filename>Packages.gz</filename> or <filename>.bz2</filename>) files (in case of a source of binary packages) and <filename>Sources.xz</filename> or a variant (in case of a source of source packages) and by analyzing their contents. When an old copy of these files is already present, APT can update it by only downloading the differences (see sidebar <xref linkend=\"sidebar.apt-pdiff\" />)."
54:msgstr "APT a besoin qu'on lui fournisse une « liste de sources de paquets » : c'est le fichier <filename>/etc/apt/sources.list</filename> qui décrira les différents emplacements (ou « sources ») publiant des paquets Debian. APT devra ensuite rapatrier la liste des paquets publiés par chacune de ces sources, ainsi que leurs en-têtes. Il réalise cette opération en téléchargeant les fichiers <filename>Packages.{gz,bz2,xz}</filename> (cas d'une source de paquets binaires) et <filename>Sources.{gz,bz2,xz}</filename> (cas d'une source de paquets sources) et en analysant leur contenu. Lorsque l'on dispose déjà d'une copie ancienne de ces fichiers, APT est capable de les mettre à jour en ne téléchargeant que les différences (voir encadré <xref linkend=\"sidebar.apt-pdiff\" />)."

>>> Working on: /root/Desktop/debian-handbook/fr-FR/09_unix-services.po
E201: invalid variables: {<replaceable>attribut</replaceable>}
1855:msgid "<literal>ATTR{<replaceable>attribute</replaceable>}</literal>: file contents of the <replaceable>attribute</replaceable> file in the <filename>/sys/<replaceable>$devpath</replaceable>/</filename> directory of the device. This is where you find the MAC address and other bus specific identifiers;"
1856:msgstr "<literal>ATTR{<replaceable>attribut</replaceable>}</literal> : contenu du fichier <replaceable>attribut</replaceable> dans le répertoire <filename>/sys/<replaceable>$devpath</replaceable>/</filename> du périphérique. C'est ici que l'on va trouver les adresses MAC et autres identifiants spécifiques à chaque bus ;"

E201: invalid variables: {<replaceable>attribut</replaceable>}
1858:msgid "<literal>KERNELS</literal>, <literal>SUBSYSTEMS</literal> and <literal>ATTRS{<replaceable>attributes</replaceable>}</literal> are variations that will try to match the different options on one of the parent devices of the current device;"
1859:msgstr "<literal>KERNELS</literal>, <literal>SUBSYSTEMS</literal> et <literal>ATTRS{<replaceable>attribut</replaceable>}</literal> sont des variantes qui vont chercher à faire correspondre les différentes options sur un des périphériques parents du périphérique actuel ;"

E201: invalid variables: {<replaceable>attribut</replaceable>}
1897:msgid "<literal>$attr{<replaceable>attribute</replaceable>}</literal> or <literal>%s{<replaceable>attribute</replaceable>}</literal>: equivalent to <literal>ATTRS{<replaceable>attribute</replaceable>}</literal>;"
1898:msgstr "<literal>$attr{<replaceable>attribut</replaceable>}</literal> ou <literal>%s{<replaceable>attribut</replaceable>}</literal> : équivalent de <literal>ATTRS{<replaceable>attribut</replaceable>}</literal> ;"

>>> Working on: /root/Desktop/debian-handbook/it-IT/09_unix-services.po

E201: invalid variables: {<replaceable>attributo</replaceable>}
1847:msgid "<literal>ATTR{<replaceable>attribute</replaceable>}</literal>: file contents of the <replaceable>attribute</replaceable> file in the <filename>/sys/<replaceable>$devpath</replaceable>/</filename> directory of the device. This is where you find the MAC address and other bus specific identifiers;"
1848:msgstr "<literal>ATTR{<replaceable>attributo</replaceable>}</literal>: il contenuto del file <replaceable>attributo</replaceable> nella directory <filename>/sys/<replaceable>$devpath</replaceable>/</filename> del dispositivo. Qui è possibile trovare l'indirizzo MAC e altri identificatori specifici dei bus;"

E201: invalid variables: {<replaceable>attributi</replaceable>}
1850:msgid "<literal>KERNELS</literal>, <literal>SUBSYSTEMS</literal> and <literal>ATTRS{<replaceable>attributes</replaceable>}</literal> are variations that will try to match the different options on one of the parent devices of the current device;"
1851:msgstr "<literal>KERNELS</literal>, <literal>SUBSYSTEMS</literal> e <literal>ATTRS{<replaceable>attributi</replaceable>}</literal> sono variazioni che cercheranno di soddisfare le diverse opzioni su uno dei dispositivi progenitori del dispositivo di corrente;"

E201: invalid variables: {<replaceable>attributo</replaceable>}
1889:msgid "<literal>$attr{<replaceable>attribute</replaceable>}</literal> or <literal>%s{<replaceable>attribute</replaceable>}</literal>: equivalent to <literal>ATTRS{<replaceable>attribute</replaceable>}</literal>;"
1890:msgstr "<literal>$attr{<replaceable>attributo</replaceable>}</literal> o <literal>%s{<replaceable>attributo</replaceable>}</literal>: equivalente a <literal>ATTRS {<replaceable>attributo</replaceable>}</literal>;"

>>> Working on: /root/Desktop/debian-handbook/ru-RU/09_unix-services.po

E201: invalid variables: {<replaceable>атрибуты</replaceable>}
2647:#. Tag: para
2648:#, no-c-format
2649:msgid "<literal>KERNELS</literal>, <literal>SUBSYSTEMS</literal> and <literal>ATTRS{<replaceable>attributes</replaceable>}</literal> are variations that will try to match the different options on one of the parent devices of the current device;"
2650:msgstr "<literal>KERNELS</literal>, <literal>SUBSYSTEMS</literal> и <literal>ATTRS{<replaceable>атрибуты</replaceable>}</literal> — это вариации, которые пытаются найти соответствие разным опциям одного из устройств, являющихся родительскими по отношению к текущему;"

E201: invalid variables: {<replaceable>атрибут</replaceable>}
2712:#. Tag: para
2713:#, no-c-format
2714:msgid "<literal>$attr{<replaceable>attribute</replaceable>}</literal> or <literal>%s{<replaceable>attribute</replaceable>}</literal>: equivalent to <literal>ATTRS{<replaceable>attribute</replaceable>}</literal>;"
2715:msgstr "<literal>$attr{<replaceable>атрибут</replaceable>}</literal> или <literal>%s{<replaceable>атрибут</replaceable>}</literal> — эквивалент <literal>ATTRS{<replaceable>атрибут</replaceable>}</literal>;"
```

Other Information:

* Using [Dennis](https://github.com/willkg/dennis)

***

Github Project : [Debian Handbook](https://anonscm.debian.org/git/debian-handbook/debian-handbook.git)

Translation Project Page : https://hosted.weblate.org/projects/debian-handbook/

Bug Description : Missing Character

Command : `dennis-cmd lint --errorsonly`

Output:

```
>>> Working on: /root/Desktop/debian-handbook/fr-FR/10_network-infrastructure.po
E102: missing right curly-brace: {
        type master;
        file "/etc/bind/db.falcot.com";
        allow-query {, {
        type master;
        file "/etc/bind/db.interne.falcot.com";
        allow-query {, {
        type master;
        file "/etc/bind/db.192.168";
        allow-query {
1441:msgid ""
1442:"\n"
1443:"zone \"falcot.com\" {\n"
1444:"        type master;\n"
1445:"        file \"/etc/bind/db.falcot.com\";\n"
1446:"        allow-query { any; };\n"
1447:"        allow-transfer {\n"
1448:"                195.20.105.149/32 ; // ns0.xname.org\n"
1449:"                193.23.158.13/32 ; // ns1.xname.org\n"
1450:"        };\n"
1451:"};\n"
1452:"\n"
1453:"zone \"internal.falcot.com\" {\n"
1454:"        type master;\n"
1455:"        file \"/etc/bind/db.internal.falcot.com\";\n"
1456:"        allow-query { 192.168.0.0/16; };\n"
1457:"};\n"
1458:"\n"
1459:"zone \"168.192.in-addr.arpa\" {\n"
1460:"        type master;\n"
1461:"        file \"/etc/bind/db.192.168\";\n"
1462:"        allow-query { 192.168.0.0/16; };\n"
1463:"};"
1464:msgstr ""
1465:"\n"
1466:"zone \"falcot.com\" {\n"
1467:"        type master;\n"
1468:"        file \"/etc/bind/db.falcot.com\";\n"
1469:"        allow-query { any; };\n"
1470:"        allow-transfer {\n"
1471:"                195.20.105.149/32 ; // ns0.xname.org\n"
1472:"                193.23.158.13/32 ; // ns1.xname.org\n"
1473:"        };\n"
1474:"};\n"
1475:"\n"
1476:"zone \"interne.falcot.com\" {\n"
1477:"        type master;\n"
1478:"        file \"/etc/bind/db.interne.falcot.com\";\n"
1479:"        allow-query { 192.168.0.0/16; };\n"
1480:"};\n"
1481:"\n"
1482:"zone \"168.192.in-addr.arpa\" {\n"
1483:"        type master;\n"
1484:"        file \"/etc/bind/db.192.168\";\n"
1485:"        allow-query { 192.168.0.0/16; };\n"
1486:"};\n"

E103: missing left curly-brace: };
}, };
}, };
}
1441:msgid ""
1442:"\n"
1443:"zone \"falcot.com\" {\n"
1444:"        type master;\n"
1445:"        file \"/etc/bind/db.falcot.com\";\n"
1446:"        allow-query { any; };\n"
1447:"        allow-transfer {\n"
1448:"                195.20.105.149/32 ; // ns0.xname.org\n"
1449:"                193.23.158.13/32 ; // ns1.xname.org\n"
1450:"        };\n"
1451:"};\n"
1452:"\n"
1453:"zone \"internal.falcot.com\" {\n"
1454:"        type master;\n"
1455:"        file \"/etc/bind/db.internal.falcot.com\";\n"
1456:"        allow-query { 192.168.0.0/16; };\n"
1457:"};\n"
1458:"\n"
1459:"zone \"168.192.in-addr.arpa\" {\n"
1460:"        type master;\n"
1461:"        file \"/etc/bind/db.192.168\";\n"
1462:"        allow-query { 192.168.0.0/16; };\n"
1463:"};"
1464:msgstr ""
1465:"\n"
1466:"zone \"falcot.com\" {\n"
1467:"        type master;\n"
1468:"        file \"/etc/bind/db.falcot.com\";\n"
1469:"        allow-query { any; };\n"
1470:"        allow-transfer {\n"
1471:"                195.20.105.149/32 ; // ns0.xname.org\n"
1472:"                193.23.158.13/32 ; // ns1.xname.org\n"
1473:"        };\n"
1474:"};\n"
1475:"\n"
1476:"zone \"interne.falcot.com\" {\n"
1477:"        type master;\n"
1478:"        file \"/etc/bind/db.interne.falcot.com\";\n"
1479:"        allow-query { 192.168.0.0/16; };\n"
1480:"};\n"
1481:"\n"
1482:"zone \"168.192.in-addr.arpa\" {\n"
1483:"        type master;\n"
1484:"        file \"/etc/bind/db.192.168\";\n"
1485:"        allow-query { 192.168.0.0/16; };\n"
1486:"};\n"
```

Other Information:

* Using [Dennis](https://github.com/willkg/dennis)