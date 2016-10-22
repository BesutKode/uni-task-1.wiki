Template
```
A link to the GitHub repository
A link to the translation project page (e.g. weblate service)
A technical description of the bug you have found
The command that you used to find the bugs
The output of the above command
Any other information you believe is relevant.
```

## TOX
Repository https://hosted.weblate.org/translate/tox/website/id/

## Mintetest
Githup Repository [https://github.com/minetest/minetest.git](https://github.com/minetest/minetest.git)
Weblate Project https://hosted.weblate.org/projects/minetest/minetest/id/

### Bugs
#### endpunc
> Checks whether punctuation at the end of the strings match.

```sh
pofilter *.po -t endpunc
```sh
# (pofilter) endpunc: Different punctuation at the end
#: src/settings_translation_file.cpp
#, fuzzy
msgid "Strength of generated normalmaps."
msgstr "Gunakan Normalmaps"

# (pofilter) endpunc: Different punctuation at the end
#, fuzzy
#~ msgid "Preload inventory textures"
#~ msgstr "Memuat tekstur..."
```

Status: Fixed Via Weblate :fire:

https://hosted.weblate.org/translate/minetest/minetest/id/?q=Gunakan+Normalmaps&search=substring&source=on&target=on&type=all&ignored=False


