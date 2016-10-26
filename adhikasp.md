# Bug 1

Github Repository : [0ad/0ad](https://github.com/0ad/0ad)  
Translation Project Page : <https://www.transifex.com/wildfire-games/0ad/>  
Bug Description : inconsistent caps usage  
Command I Used : `pofilter id.engine.po -t simplecaps`  
Output : 
```
# (pofilter) simplecaps: Different capitalization
#: lobby/XmppClient.cpp:750
msgid "unknown subtype (see logs)"
msgstr "Subtipe tak dikenali (lihat logs)"
```
fix submitted