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
Additional Info : Pull Request Sent

***

Counter : 2  
Github URL : [https://github.com/e-maxx-eng/e-maxx-eng](https://github.com/e-maxx-eng/e-maxx-eng)  
Translation project page : Github Only  
Bug Description : Typo (`calulating` should be `calculating`)  
Command : `langTool check en-US string-hashing.md`  
Output :
```
Possible spelling mistake found
Replacements :
[{'value': 'deterministic ally'}]
Context :
{'text': '...g flaw that sometimes they are not 100% deterministically correct because when there are plenty o...', 'offset': 43, 'length': 17}



This sentence does not start with an uppercase letter
Replacements :
[{'value': 'Where'}]
Context :
{'text': '...f a string  is the following function:  where  is some number.  It is reasonable to m...', 'offset': 43, 'length': 5}



Possible typo: you repeated a word
Replacements :
[{'value': 'long'}]
Context :
{'text': '...rgest numeric type - int64 i.e unsigned long long. It is obvious that if the length of th...', 'offset': 43, 'length': 9}



Possible spelling mistake found
Replacements :
[{'value': 'calculating'}]
Context :
{'text': '... hash modulo  at all times.  Example of calulating the hash of a string , which contains o...', 'offset': 43, 'length': 10}



Possible spelling mistake found
Replacements :
[{'value': 'sub strings'}]
Context :
{'text': '... hashes.  Fast calculation of hashes of substrings of given string  Problem: Given a strin...', 'offset': 43, 'length': 10}



Possible spelling mistake found
Replacements :
[{'value': 'sub string'}]
Context :
{'text': '...and indices  and , find the hash of the substring .  By definition, we have:  from:  , th...', 'offset': 43, 'length': 9}



Possible spelling mistake found
Replacements :
[{'value': 'sub string'}]
Context :
{'text': '...ring , we can calculate the hash of any substring in .  The only problem that we face in ...', 'offset': 43, 'length': 9}



Possible spelling mistake found
Replacements :
[{'value': 'sub string'}]
Context :
{'text': '..., rather than calculating the hashes of substring exactly, we calculate the hash multipli...', 'offset': 43, 'length': 9}



Possible spelling mistake found
Replacements :
[{'value': 'sub strings'}]
Context :
{'text': '...ses.  Suppose we have two hashes of two substrings, one multiplied by  and the other by . ...', 'offset': 43, 'length': 10}



Possible spelling mistake found
Replacements :
[{'value': 'sub strings'}]
Context :
{'text': '... all prefixes and then compares any two substrings in :  Applications of Hashing  Here are...', 'offset': 43, 'length': 10}



Possible spelling mistake found
Replacements :
[{'value': 'sub strings'}]
Context :
{'text': '...me. Calculating the number of different substrings of a string in  (see below) Calculating...', 'offset': 43, 'length': 10}



Possible spelling mistake found
Replacements :
[{'value': 'sub strings'}]
Context :
{'text': '...) Calculating the number of palindromic substrings in a string.   Determination of the num...', 'offset': 43, 'length': 10}



Possible spelling mistake found
Replacements :
[{'value': 'sub strings'}]
Context :
{'text': '...etermination of the number of different substrings in  a string  Problem: Given a string  ...', 'offset': 43, 'length': 10}



Possible spelling mistake found
Replacements :
[{'value': 'sub strings'}]
Context :
{'text': '...n letters, find the number of different substrings in this string.  To solve this problem,...', 'offset': 43, 'length': 10}



Possible spelling mistake found
Replacements :
[{'value': 'sub string'}]
Context :
{'text': "...t's apply the brute force approach over substring length one by one: .  For every substri...", 'offset': 43, 'length': 9}



Possible spelling mistake found
Replacements :
[{'value': 'sub string'}]
Context :
{'text': '...bstring length one by one: .  For every substring length , we construct an array of hashe...', 'offset': 43, 'length': 9}



Possible spelling mistake found
Replacements :
[{'value': 'sub strings'}]
Context :
{'text': '... we construct an array of hashes of all substrings of length . Further, we get these hashe...', 'offset': 43, 'length': 10}



Possible spelling mistake found
Replacements :
[{'value': 'sub strings'}]
Context :
{'text': '...rray is equal to the number of distinct substrings of length  in the string. This number i...', 'offset': 43, 'length': 10}
```
Additional Info : Pull Request Sent

***

Counter : 3  
Github URL : [https://github.com/e-maxx-eng/e-maxx-eng](https://github.com/e-maxx-eng/e-maxx-eng)  
Translation project page : Github Only  
Bug Description : The adverb 'always' is usually put between 'will' and 'be'.  
Command : `langTool check en-US string-hashing.md`  
Output :
```
Possible spelling mistake found
Replacements :
[{'value': 'sub string'}]
Context :
{'text': '...a string of length . The  suffix of  is substring .  What is a suffix array?  As a data s...', 'offset': 43, 'length': 9}



A determiner is probably missing here: "in the worst".
Replacements :
[{'value': 'in the worst'}]
Context :
{'text': '...re is comparison of two strings is not  in worst case it takes . So the final complexity...', 'offset': 43, 'length': 8}



The adverb 'always' is usually put between 'will' and 'be'.
Replacements :
[{'value': 'will always be'}]
Context :
{'text': '...t, that of 1 character we can say that  will  be always ranked above  so skip further compariso...', 'offset': 43, 'length': 15}



Did you forget a comma after a conjunctive/linking adverb?
Replacements :
[{'value': 'Hence,'}]
Context :
{'text': '... whole ) is 1 and  (i.e. whole ) is 0.  Hence  will be ranked above .    For the stri...', 'offset': 43, 'length': 5}



Possible spelling mistake found
Replacements :
[{'value': 'lexicographic ally'}]
Context :
{'text': '...her 4-character string, then it must be lexicographically greater somewhere in the first two char...', 'offset': 43, 'length': 17}



Did you forget a comma after a conjunctive/linking adverb?
Replacements :
[{'value': 'Similarly,'}]
Context :
{'text': '...ers of the two 4-characters strings.    Similarly we can compare 8, 16, 32  strings in at...', 'offset': 43, 'length': 9}



Possible spelling mistake found
Replacements :
[{'value': 'USA'}, {'value': 'UV'}, {'value': 'Ava'}, {'value': 'Suva'}, {'value': 'Ova'}, {'value': 'Iva'}, {'value': 'Eva'}, {'value': 'TVA'}, {'value': 'Ufa'}, {'value': 'VA'}, {'value': 'Va'}]
Context :
{'text': '...    Implementation  Practice Problems   Uva 760 - DNA Sequencing Uva 1223 - Editor ...', 'offset': 43, 'length': 3}



Possible spelling mistake found
Replacements :
[{'value': 'USA'}, {'value': 'UV'}, {'value': 'Ava'}, {'value': 'Suva'}, {'value': 'Ova'}, {'value': 'Iva'}, {'value': 'Eva'}, {'value': 'TVA'}, {'value': 'Ufa'}, {'value': 'VA'}, {'value': 'Va'}]
Context :
{'text': '...ice Problems   Uva 760 - DNA Sequencing Uva 1223 - Editor   Upcoming:  approach,  a...', 'offset': 43, 'length': 3}
```
Additional Info : Pull Request Sent