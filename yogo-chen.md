## Debian Handbook / 00b_foreword

Weblate : https://hosted.weblate.org/projects/debian-handbook/00b_foreword

Tool : [translate-toolkit](http://toolkit.translatehouse.org/)

Command : `pofilter -t doublespacing -t numbers debian-handbook-01_the-debian-project-id.po`
```
# (pofilter) numbers: Different numbers
msgid "Debian, remaining true to its initial principles, has had so much success that, today, it has reached a tremendous size. The 12 architectures offered cover 10 hardware architectures and 2 kernels (Linux and FreeBSD, although the FreeBSD-based ports are not part of the set of officially supported architectures). Furthermore, with more than 21,000 source packages, the available software can meet almost any need that one could have, whether at home or in the enterprise."
msgstr "Debian saat ini telah begitu sukses hingga mencapai ukuran yang luar biasa dengan tetap berpegangan teguh pada kedua prinsip awalnya. Sebelas arsitektur yang ditawarkan meliputi 9 arsitektur perangkat keras dan 2 kernel (Linux dan FreeBSD). Dengan 14,500 paket sumber, perangkat lunak yang tersedia ini dapat memenuhi kebutuhan siapapun: baik pengguna di rumah atau di kantor."

# (pofilter) doublespacing: Different use of double spaces
msgid "The Policy, an essential element of the Debian Project, establishes the norms ensuring both the quality of the packages and perfect interoperability of the distribution. Thanks to this Policy, Debian remains consistent despite its gigantic size. This Policy is not fixed in stone, but continuously evolves thanks to proposals formulated on the <email>debian-policy@lists.debian.org</email> mailing list. Amendments that are agreed upon by all interested parties are accepted and applied to the text by a small group of maintainers who have no editorial responsibility (they only include the modifications agreed upon by the Debian developers that are members of the above-mentioned list). You can read current amendment proposals on the bug tracking system: <ulink type=\"block\" url=\"http://bugs.debian.org/debian-policy\" />"
msgstr "Kebijakan, elemen penting dari Proyek Debian, menyediakan aturan yang memastikan kualitas paket dan interoperabilitas sempurna dari distribusi. Terima kasih pada Kebijakan ini, Debian tetap konsisten terlepas dari ukurannya yang begitu besar. Kebijakan ini tidak diukir di atas batu, namun secara terus-menerus berevolusi, terima kasih atas proposal yang diformulasikan dalam milis <email>debian-policy@lists.debian.org</email>. Amandemen yang disetujui oleh semua pihak diterima dan diterapkan ke dalam dokumen oleh kelompok kecil pengelola yang tidak memiliki tanggung jawab editorial (mereka hanya memuat modifikasi yang telah disetujui oleh pengembang Debian yang merupakan anggota dari milis debian-policy). Anda dapat membaca amandemen saat ini pada sistem pelacakan bug:  <ulink type=\"block\" url=\"http://bugs.debian.org/debian-policy\" />"

# (pofilter) numbers: Different numbers
msgid "The mailing lists are, without a doubt, the best testimony to activity on a project, since they keep track of everything that happens. Some statistics (from 2015) regarding our mailing lists speak for themselves: Debian hosts more than 240 lists, totaling 212,000 individual subscriptions. The 27,000 messages sent each month generate 476,000 e-mails daily."
msgstr "Milis ini, tanpa ragu, saksi terbaik dari aktivitas suatu proyek, karena mereka melacak semua yang terjadi. Beberapa statistik (dari 2007) dari milis yang berbicara: Debian meng-host lebih dari 180 milis, dengan 175,000 pelanggan individu. Setiap bulannya terkirim 45,000 pesan yang menghasilkan 1 juta surel setiap harinya."

# (pofilter) numbers: Different numbers
#, fuzzy
msgid "It is interesting to note that distributions derived from Debian differ greatly on this aspect, and provide a more limited installer (often confined to the i386 or amd64 architectures), but more user-friendly for the uninitiated. On the other hand, they usually refrain from straying too far from package contents in order to benefit as much as possible from the vast range of software offered without causing compatibility problems."
msgstr "Menarik dicatat bahwa distribusi yang diturunkan dari Debian, berbeda sekali dalam hal ini, dan menyediakan installer yang lebih terbatas (seringkali terbatas pada arsitektur i386), namun lebih ramah-pengguna bagi para pemula. Di sisi lain, mereka umumnya menahan diri untuk menyimpang terlalu jauh dari isi paket agar dapat mengambil untung sebanyak mungkin dari beragam perangkat lunak yang ditawarkan tanpa menimbulkan masalah kompatibilitas."

# (pofilter) numbers: Different numbers
#, fuzzy
msgid "Quantitatively, Debian is undeniably the leader in this respect, with over 21,000 source packages. Qualitatively, Debian’s policy and long testing period prior to releasing a new stable version justify its reputation for stability and consistency. As far as availability, everything is available on-line through many mirrors worldwide, with updates pushed out every six hours."
msgstr "Secara kuantitatif, Debian tak dapat dibantah merupakan pemimpin dalam hal ini dengan 14,500 sumber paket. Secara kualitatif, kebijakan Debian dan masa pengujian yang lama hingga rilis versi stabil, menjustifikasi reputasinya untuk kohesi dan kestabilan. Untuk ketersediaan, semuanya tersedia secara daring melalui banyak cermin, yang dimutakhirkan setiap 6 jam."

# (pofilter) numbers: Different numbers
#, fuzzy
msgid "Thus, to produce binaries for the <literal>arm64</literal> architecture, the project has <literal>arm64</literal> machines available. The <emphasis>buildd</emphasis> program runs on them continuously and creates binary packages for <literal>arm64</literal> from source packages sent by Debian developers."
msgstr "Sehingga, untuk menghasilkan binari dari arsitektur <literal>sparc</literal>, proyek memiliki mesin <literal>sparc</literal> tersedia (secara spesifik, merk Sun). Program <emphasis>buildd</emphasis> berjalan secara kontinu untuk membuat paket binar untuk <literal>sparc</literal> dari paket sumber yang dikirim oleh pengembang Debian."

# (pofilter) numbers: Different numbers
#, fuzzy
#| msgid "After the release of a new stable version, the Stable Release Manager manages all further development (called “revisions”, ex: 5.0.1, 5.0.2, 5.0.3 for version 5.0). These updates systematically include all security patches. They will also include the most important corrections (the maintainer of a package must prove the gravity of the problem that they wish to correct in order to have their updates included)."
msgid "After the release of a new stable version, the Stable Release Manager manages all further development (called “revisions”, ex: 7.1, 7.2, 7.3 for version 7). These updates systematically include all security patches. They will also include the most important corrections (the maintainer of a package must prove the gravity of the problem that they wish to correct in order to have their updates included)."
msgstr "Setelah rilis versi stabil baru, Stable Release Managers mengelola pengembangan selanjutnya (disebut “revisi”, contoh: 5.0.1, 5.0.2, 5.0.3 untuk versi 5.0). Pemutakhiran ini secara sistematis memuat semua security patches. Mereka juga akan memasukkan koreksi paling penting (pengelola paket harus membuktikan kegawatan dari masalah yang ingin mereka perbaiki agar update mereka dimasukkan)."
```
## Debian Handbook / 01_the-debian-project

Weblate : https://hosted.weblate.org/projects/debian-handbook/01_the-debian-project/

Tool : [translate-toolkit](http://toolkit.translatehouse.org/)

Command : `pofilter -t urls -t numbers debian-handbook-00b_foreword-id.po`
```
# (pofilter) numbers: Different numbers
# (pofilter) urls: Different URLs
#, fuzzy
msgid "Linux has gathered a fair amount of media coverage over the years; it mostly benefits the distributions supported by a real marketing department — in other words, company-backed distributions (Ubuntu, Red Hat, SUSE, Mandriva, and so on). But Debian is far from being a marginal distribution; multiple studies have shown over the years that it is widely used both on servers and on desktops. This is particularly true among webservers where Debian is the leading Linux distribution. <ulink type=\"block\" url=\"http://www.heise.de/open/artikel/Eingesetzte-Produkte-224518.html\" /> <ulink type=\"block\" url=\"http://w3techs.com/blog/entry/debian_ubuntu_extend_the_dominance_in_the_linux_web_server_market_at_the_expense_of_red_hat_centos\" />"
msgstr "Linux telah mendapatkan liputan media yang cukup adil, yang didapatkan dari keuntungan distribusi dengan dukungan dari departemen pemasar — dengan kata lain, distribusi dengan dukungan perusahaan (Ubuntu, Red Hat, Suse, Mandriva dan seterusnya). Namun Debian jauh dari distribusi yang terpinggirkan; berdasarkan kajian Jerman yang dibuat awal 2009, Debian adalah distribusi yang paling banyak digunakan pada server (dengan lebih dari perusahaan responden memiliki paling tidak satu server Debian), dan distribusi kedua yang paling banyak digunakan pada desktop (tepat di belakang Ubntu, yang merupakan turunan Debian).<ulink type=\"block\" url=\"http://www.heise.de/open/artikel/Eingesetzte-Produkte-224518.html\" />"

# (pofilter) numbers: Different numbers
#, fuzzy
msgid "Since then, we have released 6 other editions of the French book, one for each subsequent Debian release. Roland, who started working on the book as a proofreader, gradually became its co-author."
msgstr "Sejak saat itu, kami telah merilis 4 edisi lainnya berbahasa Perancis, satu untuk setiap rilis Debian. Roland Mas, yang mulai bekerja sebagai penyelaras akhir, secara bertahap menjadi penulis kedua."

# (pofilter) numbers: Different numbers
#, fuzzy
msgid "Alas, no English-speaking editor that we contacted was willing to take the risk of translating and publishing the book. Not put off by this small setback, we negotiated with our French editor Eyrolles and got back the necessary rights to translate the book into English and publish it ourselves. Thanks to a successful crowdfunding campaign, we worked on the translation between December 2011 and May 2012. The “Debian Administrator's Handbook” was born and it was published under a free-software license!"
msgstr "Singkat cerita, tidak ada penyunting yang fasih berbahasa Inggris yang kami hubungi yang berani mengambil risiko menerjemahkan dan menerbitkan buku. Tidak putus semangat dengan kondisi ini, kami putuskan untuk bernegosiasi dengan editor bahasa Perancis Eyrolles untuk memulihkan izin yang dibutuhkan untuk menerjemahkan buku ini ke bahasa Inggris dan mencoba menerbitkannya sendiri."

# (pofilter) urls: Different URLs
#, fuzzy
msgid "We had the pleasure of getting significant contributions from many free software-friendly companies and organizations. Thank you to <ulink url=\"http://www.codelutin.com\">Code Lutin</ulink>, <ulink url=\"http://eof.eu.org\">École Ouverte Francophone</ulink>, <ulink url=\"http://www.evolix.fr\">Evolix</ulink>, <ulink url=\"http://www.fantinibakery.com\">Fantini Bakery</ulink>, <ulink url=\"http://fsffrance.org\">FSF France</ulink>, <ulink url=\"http://www.offensive-security.com\">Offensive Security</ulink> (the company behind <ulink url=\"http://www.kali.org\">Kali Linux</ulink>), <ulink url=\"http://www.opensides.be\">Opensides</ulink>, <ulink url=\"http://www.proxmox.com\">Proxmox Server Solutions Gmbh</ulink>, SSIELL (Société Solidaire d'Informatique En Logiciels Libres), and <ulink url=\"http://www.syminet.com\">Syminet</ulink>."
msgstr "Kami menikmati telah mendapatkan kontribusi yang signifikan dari perusahaan dan organisasi yang ramah terhadap perangkat lunak bebas. Terima kasih pada <ulink url=\"http://www.codelutin.com\">Code Lutin</ulink>, <ulink url=\"http://eof.eu.org\">École Ouverte Francophone</ulink>, <ulink url=\"http://www.evolix.fr\">Evolix</ulink>, <ulink url=\"http://www.fantinibakery.com\">Fantini Bakery</ulink>, <ulink url=\"http://fsffrance.org\">FSF France</ulink>, <ulink url=\"http://www.offensive-security.com\">Offensive Security</ulink> (perusahaan di belakang <ulink url=\"http://www.backtrack-linux.org\">BackTrack Linux</ulink>), <ulink url=\"http://www.opensides.be\">Opensides</ulink>, <ulink url=\"http://www.proxmox.com\">Proxmox Server Solutions Gmbh</ulink>, SSIELL (Société Solidaire d'Informatique En Logiciels Libres), dan <ulink url=\"http://www.syminet.com\">Syminet</ulink>."
```

## Arandr

Github project : [haad/arandr](https://github.com/haad/arandr)

Translation files : [arandr/data/po](https://github.com/haad/arandr/tree/master/data/po)

Tool : [translate-toolkit](http://toolkit.translatehouse.org/)

***

File : [br.po](https://github.com/haad/arandr/blob/master/data/po/br.po)

Command : `pofilter -t endwhitespace -t puncspacing br.po`

    # (pofilter) puncspacing: Different spacing around punctuation
    #: screenlayout/metacity.py:305

    msgid ""
    "Click on a button in the left column and press a key combination you want to bind to a certain screen layout. (Use backspace to clear accelerators, escape to abort editing.) Then, select one or more layouts in the right column.\n"
    "\n"
    "This will only work if you use metacity or another program reading its configuration."
    msgstr "Klikit war ur bouton eus ar bann kleiz ha lakait ar berradenn a-zere evit un aozadur eus ar skrammoù (implijit an douchenn Distro evit diverkañ ur berradenn pe Echap. evit nullañ). Mont a raio en dro ma implijit metacity nemetken pe ur meziant all oc'h implij ar memes kefluniadur."

    # (pofilter) endwhitespace: Different whitespace at the end
    #: screenlayout/widget.py:61

    msgid ""
    "Your configuration does not include an active monitor. Do you want to apply "
    "the configuration?"
    msgstr "Ho kefluniadur n'eus skramm gweredekaet ebet. C'hoant ho peus arloañ ouzh ar c'hefluniadur memestra ? "

File : [bs.po](https://github.com/haad/arandr/blob/master/data/po/bs.po)

Command : `pofilter -t startpunc -t doublespacing -t sentencecount bs.po`

    # (pofilter) startpunc: Different punctuation at the start
    #: screenlayout/gui.py:117

    msgid "_Layout"
    msgstr "Raspored"

    # (pofilter) doublespacing: Different use of double spaces
    #: screenlayout/metacity.py:255

    #, python-format

    msgid "No files in %(folder)r. Save a layout first."
    msgstr "Nema datoteka u  %(folder)r. Spremite raspored prvo."

    # (pofilter) sentencecount: Different number of sentences: 2 ≠ 1
    #: screenlayout/widget.py:61

    msgid ""
    "Your configuration does not include an active monitor. Do you want to apply "
    "the configuration?"
    msgstr ""
    "Vaša konfiguracija ne uključuje aktivni monitor, Želite li je primjeniti?"

File : [ca.po](https://github.com/haad/arandr/blob/master/data/po/ca.po)

Command : `pofilter -t startpunc ca.po`

    # (pofilter) startpunc: Different punctuation at the start
    #: screenlayout/gui.py:130

    msgid "_Outputs"
    msgstr "S_ortides"

    # (pofilter) startpunc: Different punctuation at the start
    #: screenlayout/gui.py:136

    msgid "_Help"
    msgstr "A_juda"

File : [es.po](https://github.com/haad/arandr/blob/master/data/po/es.po)

Command : `pofilter -t startpunc -t simplecaps es.po`

    # (pofilter) startpunc: Different punctuation at the start
    #: screenlayout/gui.py:133

    msgid "_System"
    msgstr "S_istema"

    # (pofilter) simplecaps: Different capitalization
    #: screenlayout/metacity.py:285

    msgid ""
    "In order to configure metacity, you need to have the python gconf module "
    "installed."
    msgstr ""
    "Con el fin de configurar Metacity, necesita tener instalado el módulo gconf "
    "de python."

File : [fr.po](https://github.com/haad/arandr/blob/master/data/po/fr.po)

Command : `pofilter -t startpunc -t endpunc -t sentencecount fr.po`

    # (pofilter) startpunc: Different punctuation at the start
    #: screenlayout/gui.py:130

    msgid "_Outputs"
    msgstr "É_crans"

    # (pofilter) endpunc: Different punctuation at the end
    #: screenlayout/metacity.py:135

    msgid "New accelerator..."
    msgstr "Nouveau raccourci…"

    # (pofilter) sentencecount: Different number of sentences: 3 ≠ 2
    #: screenlayout/metacity.py:305

    msgid ""
    "Click on a button in the left column and press a key combination you want to "
    "bind to a certain screen layout. (Use backspace to clear accelerators, "
    "escape to abort editing.) Then, select one or more layouts in the right "
    "column.\n"
    "\n"
    "This will only work if you use metacity or another program reading its "
    "configuration."
    msgstr ""
    "Cliquez sur un bouton de la colonne de gauche puis saisissez le raccourci "
    "voulu pour une disposition des écrans (utilisez la touche RetArr pour "
    "supprimer un raccourci ou Echap. pour annuler).\n"
    "\n"
    "Cela ne fonctionnera que si vous utilisez metacity ou un autre programme "
    "utilisant sa configuration."

    # (pofilter) sentencecount: Different number of sentences: 2 ≠ 1
    # (pofilter) endpunc: Different punctuation at the end
    #: screenlayout/widget.py:61

    msgid ""
    "Your configuration does not include an active monitor. Do you want to apply "
    "the configuration?"
    msgstr ""
    "Votre configuration n'inclut aucun écran actif, Voulez vous quand même "
    "appliquer la configuration ?"

File : [gl.po](https://github.com/haad/arandr/blob/master/data/po/gl.po)

Command : `pofilter -t startpunc -t simplecaps gl.po`

    # (pofilter) startpunc: Different punctuation at the start
    #: screenlayout/gui.py:133

    msgid "_System"
    msgstr "S_istema"

    # (pofilter) startpunc: Different punctuation at the start
    #: screenlayout/metacity.py:54

    msgid "Action"
    msgstr "_Acción"

    # (pofilter) simplecaps: Different capitalization
    #: screenlayout/metacity.py:285

    msgid ""
    "In order to configure metacity, you need to have the python gconf module "
    "installed."
    msgstr ""
    "Coa fin de configurar Metacity, precisa ter instalado o módulo gconf de "
    "python."

File : [hu.po](https://github.com/haad/arandr/blob/master/data/po/hu.po)

Command : `pofilter -t endpunc -t simplecaps -t puncspacing hu.po`

    # (pofilter) endpunc: Different punctuation at the end
    #: screenlayout/metacity.py:135

    msgid "New accelerator..."
    msgstr "Új gyorsbillentyű…"

    # (pofilter) simplecaps: Different capitalization
    #: screenlayout/metacity.py:228

    msgid "incompatible configuration"
    msgstr "Inkompatibilis konfiguráció"

    # (pofilter) endpunc: Different punctuation at the end
    #: screenlayout/metacity.py:284

    msgid "gconf not available."
    msgstr "gconf nem elérhető"

    # (pofilter) puncspacing: Different spacing around punctuation
    #: screenlayout/metacity.py:305

    msgid ""
    "Click on a button in the left column and press a key combination you want to "
    "bind to a certain screen layout. (Use backspace to clear accelerators, "
    "escape to abort editing.) Then, select one or more layouts in the right "
    "column.\n"
    "\n"
    "This will only work if you use metacity or another program reading its "
    "configuration."
    msgstr ""
    "Kattints a baloldali oszlopban lévő gombra, aztán nyomd meg azt a "
    "billentyűkombinációt, amihez hozzá szeretnéd rendelni a képernyőelrendezést "
    "(A Backspace törli a gyorsbillentyűt, az Escape kilép s szerkesztésből ). "
    "Ezután válassz ki egy vagy több elrendezést a jobboldali oszlopból.\n"
    "\n"
    "Ez a beállítás csak akkor működik, ha metacity-t használsz vagy egy másik "
    "alaklmazás használja a beállításait."

File : [it.po](https://github.com/haad/arandr/blob/master/data/po/it.po)

Command : `pofilter -t endpunc -t puncspacing -t sentencecount it.po`

    # (pofilter) endpunc: Different punctuation at the end
    #: screenlayout/metacity.py:284

    msgid "gconf not available."
    msgstr "gconf non disponibile"

    # (pofilter) puncspacing: Different spacing around punctuation
    # (pofilter) sentencecount: Different number of sentences: 3 ≠ 4
    #: screenlayout/metacity.py:305

    msgid ""
    "Click on a button in the left column and press a key combination you want to "
    "bind to a certain screen layout. (Use backspace to clear accelerators, "
    "escape to abort editing.) Then, select one or more layouts in the right "
    "column.\n"
    "\n"
    "This will only work if you use metacity or another program reading its "
    "configuration."
    msgstr ""
    "Cliccare su un pulsante nella colonna di sinistra e digitare una "
    "combinazione tasti da utilizzare per un certo layout dello schermo. "
    "(Utilizzare backspace per eliminare gli acceleratori, esc per annullare la "
    "modifica. Selezionare in seguito uno o più layout nella colonna di destra.\n"
    "\n"
    "Questo metodo funzione solo se si utilizza metacity o un altro programma "
    "capace di leggere la sua configurazione."

File : [lt.po](https://github.com/haad/arandr/blob/master/data/po/lt.po)

Command : `pofilter -t startpunc -t doublequoting lt.po`

    # (pofilter) startpunc: Different punctuation at the start
    #: screenlayout/gui.py:128

    msgid "_View"
    msgstr "R_odymas"

    # (pofilter) doublequoting: Different quotation marks
    #: screenlayout/metacity.py:285

    msgid ""
    "In order to configure metacity, you need to have the python gconf module "
    "installed."
    msgstr ""
    "Norint konfigūruoti „metacity“, turi būti įdiegtas python gconf modulis."

    # (pofilter) doublequoting: Different quotation marks
    #: screenlayout/metacity.py:305

    msgid ""
    "Click on a button in the left column and press a key combination you want to "
    "bind to a certain screen layout. (Use backspace to clear accelerators, "
    "escape to abort editing.) Then, select one or more layouts in the right "
    "column.\n"
    "\n"
    "This will only work if you use metacity or another program reading its "
    "configuration."
    msgstr ""
    "Spustelėkite ant mygtuko dešiniame stulpelyje ir paspauskite klavišų "
    "kombinaciją kurią norėsite naudoti tam ekranų išdėstymui. (Sparčiojo klavišo "
    "išvalymui naudokite „Backspace“ klavišą, o redagavimo nutraukimui - "
    "„Escape“.) Tada pasirinkite vieną ar kelis išdėstymus, iš dešinio "
    "stulpelio.\n"
    "\n"
    "Tai veiks tik tada jei naudojate „metacity“ ar kitą langų tvarkyklę "
    "skaitančią tą konfigūraciją."

File : [pl.po](https://github.com/haad/arandr/blob/master/data/po/pl.po)

Command : `pofilter -t endpunc pl.po`

    # (pofilter) endpunc: Different punctuation at the end
    #: screenlayout/metacity.py:135

    msgid "New accelerator..."
    msgstr "Nowa kombinacja…"

File : [ro.po](https://github.com/haad/arandr/blob/master/data/po/ro.po)

Command : `pofilter -t endpunc -t puncspacing -t sentencecount ro.po`

    # (pofilter) endpunc: Different punctuation at the end
    #: screenlayout/metacity.py:135

    msgid "New accelerator..."
    msgstr "Adăugare combinaţie taste.."

    # (pofilter) endpunc: Different punctuation at the end
    #: screenlayout/metacity.py:285

    msgid ""
    "In order to configure metacity, you need to have the python gconf module "
    "installed."
    msgstr ""
    "Pentru configurare metacity, modulul python gconf trebuie să fie instalat"

    # (pofilter) puncspacing: Different spacing around punctuation
    # (pofilter) sentencecount: Different number of sentences: 3 ≠ 2
    #: screenlayout/metacity.py:305

    msgid ""
    "Click on a button in the left column and press a key combination you want to "
    "bind to a certain screen layout. (Use backspace to clear accelerators, "
    "escape to abort editing.) Then, select one or more layouts in the right "
    "column.\n"
    "\n"
    "This will only work if you use metacity or another program reading its "
    "configuration."
    msgstr ""
    "Faceţi click pe un buton în coloana din stânga apoi apăsaţi combinaţia de "
    "taste dorită la o anume configuraţie de ecrane (utilizaţi backspace pentru "
    "ştergere sau escape pentru abandonare).\n"
    "\n"
    "Aceasta nu funcţionează decât dacă utilizaţi metacity sau alt program "
    "compatibil la citire."

    # (pofilter) sentencecount: Different number of sentences: 2 ≠ 1
    #: screenlayout/widget.py:61

    msgid ""
    "Your configuration does not include an active monitor. Do you want to apply "
    "the configuration?"
    msgstr ""
    "Configuraţia aleasă nu include niciun ecran activ: se aplică totuşi "
    "configuraţia?"

File : [uk.po](https://github.com/haad/arandr/blob/master/data/po/uk.po)

Command : `pofilter -t doublequoting -t sentencecount uk.po`

    # (pofilter) doublequoting: Different quotation marks
    #. # translators, please translate in the style of "Another XRandR GUI

    #. # (ein weiteres GUI für XRandR)" so users get both the explanation of

    #. # the acronym and a localized version.

    #: screenlayout/meta.py:27

    msgid "Another XRandR GUI"
    msgstr "«Another XRandR GUI» (черговий графічний інтерфейс для XRandR)"

    # (pofilter) doublequoting: Different quotation marks
    #: screenlayout/metacity.py:285

    msgid ""
    "In order to configure metacity, you need to have the python gconf module "
    "installed."
    msgstr "Щоб налаштувати Metacity, потрібно встановити Python-модуль «gconf»."

    # (pofilter) sentencecount: Different number of sentences: 3 ≠ 4
    #: screenlayout/metacity.py:305

    msgid ""
    "Click on a button in the left column and press a key combination you want to "
    "bind to a certain screen layout. (Use backspace to clear accelerators, "
    "escape to abort editing.) Then, select one or more layouts in the right "
    "column.\n"
    "\n"
    "This will only work if you use metacity or another program reading its "
    "configuration."
    msgstr ""
    "Натисніть на кнопку в лівій колонці та введіть комбінацію клавіш, щоб "
    "асоціювати її з певним компонування. (Замість введення натисніть backspace, "
    "щоб стерти комбінацію, або escape, щоб скасувати редагування). Тоді оберіть "
    "відповідне компонування в правій колонці.\n"
    "\n"
    "Це працюватиме лише за наявності Metacity чи програми, яка використовує його "
    "налаштування."