Repo link : https://commons-app.github.io/  
Translation project page : https://hosted.weblate.org/projects/commons-app/  
Bug description : Syntax error (invalid variables)  
Command : dennis-cmd lint --errorsonly [PATH]\commons-app-strings-zh_hans.po    

Output :
```
>>> Working on: [PATH]\commons-app-strings-zh_hans.po
E201: invalid variables: %d
204:msgctxt "contributions_subtitle"
205:msgid "No uploads yet"
206:msgid_plural "1 upload"
207:msgstr[0] "%d???"

Totals
  Errors:       1
```
