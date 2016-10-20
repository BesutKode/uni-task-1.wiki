# Turfa Auliarachman
## Tool
The `langTool` script is shared at [https://github.com/turfaa/languagetool](https://github.com/turfaa/languagetool).

## List of Bugs
Counter : 1  
Github URL : [https://github.com/e-maxx-eng/e-maxx-eng](https://github.com/e-maxx-eng/e-maxx-eng)  
Translation project page : Github Only  
Bug Description : Typo (`occurences` should be `occurrences`)  
Command : `langTool check en-US rabin-karp.md`  
Output :
```
Possible spelling mistake found
Replacements :
[{'value': 'Karl'}, {'value': 'Harp'}, {'value': 'Carp'}, {'value': 'Warp'}, {'value': 'Kara'}, {'value': 'Kart'}, {'value': 'Earp'}, {'value': 'Kari'}, {'value': 'Karo'}, {'value': 'Tarp'}]
Context :
{'offset': 43, 'text': '...his algorithm was authored by Rabin and Karp in 1987.  Problem: Given two strings - ...', 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'occurrences'}]
Context :
{'offset': 43, 'text': '... text and if it does, enumerate all its occurences in  time.  Algorithm: Calculate the has...', 'length': 10}



Possible spelling mistake found
Replacements :
[{'value': 'sub string'}]
Context :
{'offset': 43, 'text': '...xes of the text . Now, we can compare a substring of length  with  in constant time using...', 'length': 9}



Possible spelling mistake found
Replacements :
[{'value': 'sub string'}]
Context :
{'offset': 43, 'text': '...the calculated hashes. So, compare each substring of length  with the pattern. This will ...', 'length': 9}



Did you forget a comma after a conjunctive/linking adverb?
Replacements :
[{'value': 'Hence,'}]
Context :
{'offset': 43, 'text': '...ttern. This will take a total of  time. Hence the final complexity of the algorithm i...', 'length': 5}



Possible spelling mistake found
Replacements :
[{'value': 'sub string'}]
Context :
{'offset': 43, 'text': '... of the pattern and  for comparing each substring of length  with the pattern.  Implement...', 'length': 9}
```
Additional Info : Not Yet Fixed