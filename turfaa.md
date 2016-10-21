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

***

Counter : 4  
Github URL : [https://github.com/e-maxx-eng/e-maxx-eng](https://github.com/e-maxx-eng/e-maxx-eng)  
Translation project page : Github Only  
Bug Description : Typo (`hte` should be `the`)  
Command : `langTool check en-US determinant-gauss.md`  
Output :
```
Possible spelling mistake found
Replacements :
[{'value': 'the'}, {'value': 'he'}, {'value': 'hate'}, {'value': 'ate'}, {'value': 'hue'}, {'value': 'GTE'}, {'value': 'Hts'}, {'value': 'HT'}, {'value': 'He'}, {'value': 'Rte'}, {'value': 'Ste'}, {'value': 'Te'}, {'value': 'Ute'}, {'value': 'hie'}, {'value': 'hoe'}, {'value': 'ht'}, {'value': 'ite'}, {'value': 'rte'}, {'value': 'ht e'}]
Context :
{'length': 3, 'text': '...algorithm to compute the determinant of hte matrix in comlexity .  It should be not...', 'offset': 43}



Possible spelling mistake found
Replacements :
[{'value': 'complexity'}]
Context :
{'length': 9, 'text': '...ompute the determinant of hte matrix in comlexity .  It should be noted that if at some p...', 'offset': 43}
```
Additional Info : Pull Request Merged

***

Counter : 5  
Github URL : [https://github.com/e-maxx-eng/e-maxx-eng](https://github.com/e-maxx-eng/e-maxx-eng)  
Translation project page : Github Only  
Bug Description : Typo (`comlexity` should be `complexity`)  
Command : `langTool check en-US determinant-gauss.md`  
Output :
```
Possible spelling mistake found
Replacements :
[{'value': 'the'}, {'value': 'he'}, {'value': 'hate'}, {'value': 'ate'}, {'value': 'hue'}, {'value': 'GTE'}, {'value': 'Hts'}, {'value': 'HT'}, {'value': 'He'}, {'value': 'Rte'}, {'value': 'Ste'}, {'value': 'Te'}, {'value': 'Ute'}, {'value': 'hie'}, {'value': 'hoe'}, {'value': 'ht'}, {'value': 'ite'}, {'value': 'rte'}, {'value': 'ht e'}]
Context :
{'length': 3, 'text': '...algorithm to compute the determinant of hte matrix in comlexity .  It should be not...', 'offset': 43}



Possible spelling mistake found
Replacements :
[{'value': 'complexity'}]
Context :
{'length': 9, 'text': '...ompute the determinant of hte matrix in comlexity .  It should be noted that if at some p...', 'offset': 43}
```
Additional Info : Pull Request Merged

***

Counter : 6  
Github URL : [https://github.com/e-maxx-eng/e-maxx-eng](https://github.com/e-maxx-eng/e-maxx-eng)  
Translation project page : Github Only  
Bug Description : Double word (`and and` should be `and`)  
Command : `langTool check en-US determinant-krautt.md`  
Output :
```
Possible typo: you repeated a word
Replacements :
[{'value': 'and'}]
Context :
{'offset': 43, 'text': '...osition of matrix  as  where L is lower and and U is upper triangular matrix. Without l...', 'length': 7}



Possible spelling mistake found
Replacements :
[{'value': 'convertible'}, {'value': 'infertile'}, {'value': 'revertible'}]
Context :
{'offset': 43, 'text': '...U.  There is a theorem stating that any invertible matrix has a LU-decomposition, and it i...', 'length': 10}



Did you mean  "recalled"?
Replacements :
[{'value': 'recalled'}]
Context :
{'offset': 43, 'text': '...ciple minors are non-zero. It should be recall that we consider only such decompositio...', 'length': 6}



Possible typo: you repeated a word
Replacements :
[{'value': 'for'}]
Context :
{'offset': 43, 'text': '...and U using the following steps:   Let  for  For each  perform:   For  find value :  whe...', 'length': 8}



This sentence does not start with an uppercase letter
Replacements :
[{'value': 'Where'}]
Context :
{'offset': 43, 'text': '...For each  perform:   For  find value :  where the sum is over all . Next, for  have: ...', 'length': 5}
```
Additional Info :Pull Request Merged

***

Counter : 7  
Github URL : [https://github.com/e-maxx-eng/e-maxx-eng](https://github.com/e-maxx-eng/e-maxx-eng)  
Translation project page : Github Only  
Bug Description : Grammar error (`It should be recall` should be `It should be recalled`)  
Command : `langTool check en-US determinant-krautt.md`  
Output :
```
Possible typo: you repeated a word
Replacements :
[{'value': 'and'}]
Context :
{'offset': 43, 'text': '...osition of matrix  as  where L is lower and and U is upper triangular matrix. Without l...', 'length': 7}



Possible spelling mistake found
Replacements :
[{'value': 'convertible'}, {'value': 'infertile'}, {'value': 'revertible'}]
Context :
{'offset': 43, 'text': '...U.  There is a theorem stating that any invertible matrix has a LU-decomposition, and it i...', 'length': 10}



Did you mean  "recalled"?
Replacements :
[{'value': 'recalled'}]
Context :
{'offset': 43, 'text': '...ciple minors are non-zero. It should be recall that we consider only such decompositio...', 'length': 6}



Possible typo: you repeated a word
Replacements :
[{'value': 'for'}]
Context :
{'offset': 43, 'text': '...and U using the following steps:   Let  for  For each  perform:   For  find value :  whe...', 'length': 8}



This sentence does not start with an uppercase letter
Replacements :
[{'value': 'Where'}]
Context :
{'offset': 43, 'text': '...For each  perform:   For  find value :  where the sum is over all . Next, for  have: ...', 'length': 5}
```
Additional Info : Pull Request Merged

***

Counter : 8  
Github URL : [https://github.com/e-maxx-eng/e-maxx-eng](https://github.com/e-maxx-eng/e-maxx-eng)  
Translation project page : Github Only  
Bug Description : Grammar error (`In many implementation` should be `In many implementations`)  
Command : `langTool check en-US linear-system-gauss.md`  
Output :
```
Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '...m:  a{11} x1 + a{12} x2 + \\dots + a{1m} xm = b1 a{21} x1 + a{22} x2 + \\dots + a{2m...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '... b1 a{21} x1 + a{22} x2 + \\dots + a{2m} xm = b2 \\dots a{n1} x1 + a{n2} x2 + \\dots ...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'NM'}, {'value': 'no'}, {'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'NP'}, {'value': 'nu'}, {'value': 'Nam'}, {'value': 'um'}, {'value': 'NY'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'N'}, {'value': 'NB'}, {'value': 'NC'}, {'value': 'ND'}, {'value': 'NE'}, {'value': 'NF'}, {'value': 'NH'}, {'value': 'NJ'}, {'value': 'NR'}, {'value': 'NS'}, {'value': 'NT'}, {'value': 'NV'}, {'value': 'NW'}, {'value': 'NZ'}, {'value': 'Na'}, {'value': 'Nb'}, {'value': 'Nd'}, {'value': 'Ne'}, {'value': 'Ni'}, {'value': 'No'}, {'value': 'Np'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'em'}, {'value': 'm'}, {'value': 'n'}, {'value': 'ne'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'n m'}]
Context :
{'text': '...2 \\dots a{n1} x1 + a{n2} x2 + \\dots + a{nm} xm = b_n  where the coefficients  (for...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '...ots a{n1} x1 + a{n2} x2 + \\dots + a{nm} xm = b_n  where the coefficients  (for  fr...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'ban'}, {'value': 'Ben'}, {'value': 'bin'}, {'value': 'bun'}]
Context :
{'text': '...{n1} x1 + a{n2} x2 + \\dots + a{nm} xm = b_n  where the coefficients  (for  from 1 t...', 'offset': 43, 'length': 3}



This sentence does not start with an uppercase letter
Replacements :
[{'value': 'Where'}]
Context :
{'text': '...x1 + a{n2} x2 + \\dots + a{nm} xm = b_n  where the coefficients  (for  from 1 to ,  fr...', 'offset': 43, 'length': 5}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '....:  a{11} x1 + a{12} x2 + \\dots + a{1m} xm \\equiv b1 \\pmod p a{21} x1 + a{22} x2 +...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'mod'}, {'value': 'pod'}, {'value': 'prod'}, {'value': 'plod'}, {'value': 'PMed'}, {'value': 'p mod'}]
Context :
{'text': '... a{12} x2 + \\dots + a{1m} xm \\equiv b1 \\pmod p a{21} x1 + a{22} x2 + \\dots + a{2m} x...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '...d p a{21} x1 + a{22} x2 + \\dots + a{2m} xm \\equiv b2 \\pmod p \\dots a{n1} x1 + a{n2...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'mod'}, {'value': 'pod'}, {'value': 'prod'}, {'value': 'plod'}, {'value': 'PMed'}, {'value': 'p mod'}]
Context :
{'text': '... a{22} x2 + \\dots + a{2m} xm \\equiv b2 \\pmod p \\dots a{n1} x1 + a{n2} x2 + \\dots + a...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'NM'}, {'value': 'no'}, {'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'NP'}, {'value': 'nu'}, {'value': 'Nam'}, {'value': 'um'}, {'value': 'NY'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'N'}, {'value': 'NB'}, {'value': 'NC'}, {'value': 'ND'}, {'value': 'NE'}, {'value': 'NF'}, {'value': 'NH'}, {'value': 'NJ'}, {'value': 'NR'}, {'value': 'NS'}, {'value': 'NT'}, {'value': 'NV'}, {'value': 'NW'}, {'value': 'NZ'}, {'value': 'Na'}, {'value': 'Nb'}, {'value': 'Nd'}, {'value': 'Ne'}, {'value': 'Ni'}, {'value': 'No'}, {'value': 'Np'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'em'}, {'value': 'm'}, {'value': 'n'}, {'value': 'ne'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'n m'}]
Context :
{'text': '...p \\dots a{n1} x1 + a{n2} x2 + \\dots + a{nm} xm \\equiv b_n \\pmod p  Gauss  Strictly...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '...ots a{n1} x1 + a{n2} x2 + \\dots + a{nm} xm \\equiv b_n \\pmod p  Gauss  Strictly spe...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'ban'}, {'value': 'Ben'}, {'value': 'bin'}, {'value': 'bun'}]
Context :
{'text': '...x1 + a{n2} x2 + \\dots + a{nm} xm \\equiv b_n \\pmod p  Gauss  Strictly speaking, the ...', 'offset': 43, 'length': 3}



Possible spelling mistake found
Replacements :
[{'value': 'mod'}, {'value': 'pod'}, {'value': 'prod'}, {'value': 'plod'}, {'value': 'PMed'}, {'value': 'p mod'}]
Context :
{'text': '...a{n2} x2 + \\dots + a{nm} xm \\equiv b_n \\pmod p  Gauss  Strictly speaking, the method...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'nth'}, {'value': 'Th'}]
Context :
{'text': '...sense, it behaves as if vector  was the -th column of matrix .  As a result, after ...', 'offset': 43, 'length': 3}



The verb 'will' requires the base form of the verb: "consist"
Replacements :
[{'value': 'consist'}]
Context :
{'text': '... step, the first column of matrix  will consists of  on the first row, and  in other row...', 'offset': 43, 'length': 8}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...ed scheme left out many details. At the th step, if  is zero, we cannot apply dire...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...w: find one row of the matrix where the th column is non-zero, and then swap the t...', 'offset': 43, 'length': 2}



Possible agreement error. The noun implementation seems to be countable; consider using: "many implementations".
Replacements :
[{'value': 'many implementations'}]
Context :
{'text': '...swapping rows is much easier to do.  In many implementation, when , you can see people still swap t...', 'offset': 43, 'length': 19}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...hen , you can see people still swap the th row with some pivoting row, using some ...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...In these cases, the pivoting element in th step may not be found. This means that ...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...ay not be found. This means that on the th column, starting from the current line,...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '... subsequent variables and just skip the th column (this is equivalent to removing ...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...umn (this is equivalent to removing the th column of the matrix).  So, some of the...', 'offset': 43, 'length': 2}



Consider using "some".
Replacements :
[{'value': 'some'}]
Context :
{'text': '...ving the th column of the matrix).  So, some of the variables in the process can be found t...', 'offset': 43, 'length': 11}



The pronoun 'they' must be used with a non-third-person form of a verb: "satisfy"
Replacements :
[{'value': 'satisfy'}]
Context :
{'text': '...n to the original SLAE to check if they satisfies.  Implementation  Following is an imple...', 'offset': 43, 'length': 9}



Possible spelling mistake found
Replacements :
[{'value': 'Gauss'}]
Context :
{'text': '...rent column.  The input to the function gauss is the system matrix . The last column ...', 'offset': 43, 'length': 5}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...nt. In this implementation, the current th line is not divided by  as described ab...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '... matrix (though apparently dividing the th line can help reducing errors). After f...', 'offset': 43, 'length': 2}



The verb 'help' is used with infinitive: "to reduce" or "reduce".
Replacements :
[{'value': 'to reduce'}, {'value': 'reduce'}]
Context :
{'text': '...pparently dividing the th line can help reducing errors). After finding a solution, it i...', 'offset': 43, 'length': 8}



The verb 'can' requires the base form of the verb: "use"
Replacements :
[{'value': 'use'}]
Context :
{'text': '...lving SLAE in some module, we can still used the described algorithm. However, in ca...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'bit wise'}]
Context :
{'text': '...elimination much more effectively using bitwise operations and C++ bitset data types:  ...', 'offset': 43, 'length': 7}



Possible spelling mistake found
Replacements :
[{'value': 'BITNET'}, {'value': 'bit set'}]
Context :
{'text': '...tively using bitwise operations and C++ bitset data types:  Since we use bit compress,...', 'offset': 43, 'length': 6}



If this is used as a verb, it usually requires the infinitive: "to pivot".
Replacements :
[{'value': 'to pivot'}]
Context :
{'text': '... about different heuristics of choosing pivoting row  There is no general rule for what ...', 'offset': 43, 'length': 8}



Possible spelling mistake found
Replacements :
[{'value': 'among st'}]
Context :
{'text': '...ing" - where the pivoting row is search amongst all elements of the whose submatrix (fr...', 'offset': 43, 'length': 7}



Possible spelling mistake found
Replacements :
[{'value': 'Spot'}]
Context :
{'text': '...in the first step.  Practice Problems   Spoj - Xor maximisation Codechef - Knight Mo...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'maximization'}]
Context :
{'text': '...t step.  Practice Problems   Spoj - Xor maximisation Codechef - Knight Moving Lightoj - Grap...', 'offset': 43, 'length': 12}



Possible spelling mistake found
Replacements :
[{'value': 'Light'}, {'value': 'Lift'}, {'value': 'Lights'}, {'value': 'Lifted'}, {'value': 'Lighter'}, {'value': 'Lifts'}, {'value': 'Lightly'}, {'value': 'Lighted'}, {'value': 'Lighten'}, {'value': 'Lifter'}, {'value': 'Liftoff'}, {'value': 'Righto'}]
Context :
{'text': '...r maximisation Codechef - Knight Moving Lightoj - Graph Coloring  ', 'offset': 43, 'length': 7}
```
Additional Info : Pull Request Merged

***

Counter : 9  
Github URL : [https://github.com/e-maxx-eng/e-maxx-eng](https://github.com/e-maxx-eng/e-maxx-eng)  
Translation project page : Github Only  
Bug Description : Grammar error (`We can still used` should be `We can still use`)  
Command : `langTool check en-US linear-system-gauss.md`  
Output :
```
Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '...m:  a{11} x1 + a{12} x2 + \\dots + a{1m} xm = b1 a{21} x1 + a{22} x2 + \\dots + a{2m...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '... b1 a{21} x1 + a{22} x2 + \\dots + a{2m} xm = b2 \\dots a{n1} x1 + a{n2} x2 + \\dots ...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'NM'}, {'value': 'no'}, {'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'NP'}, {'value': 'nu'}, {'value': 'Nam'}, {'value': 'um'}, {'value': 'NY'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'N'}, {'value': 'NB'}, {'value': 'NC'}, {'value': 'ND'}, {'value': 'NE'}, {'value': 'NF'}, {'value': 'NH'}, {'value': 'NJ'}, {'value': 'NR'}, {'value': 'NS'}, {'value': 'NT'}, {'value': 'NV'}, {'value': 'NW'}, {'value': 'NZ'}, {'value': 'Na'}, {'value': 'Nb'}, {'value': 'Nd'}, {'value': 'Ne'}, {'value': 'Ni'}, {'value': 'No'}, {'value': 'Np'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'em'}, {'value': 'm'}, {'value': 'n'}, {'value': 'ne'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'n m'}]
Context :
{'text': '...2 \\dots a{n1} x1 + a{n2} x2 + \\dots + a{nm} xm = b_n  where the coefficients  (for...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '...ots a{n1} x1 + a{n2} x2 + \\dots + a{nm} xm = b_n  where the coefficients  (for  fr...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'ban'}, {'value': 'Ben'}, {'value': 'bin'}, {'value': 'bun'}]
Context :
{'text': '...{n1} x1 + a{n2} x2 + \\dots + a{nm} xm = b_n  where the coefficients  (for  from 1 t...', 'offset': 43, 'length': 3}



This sentence does not start with an uppercase letter
Replacements :
[{'value': 'Where'}]
Context :
{'text': '...x1 + a{n2} x2 + \\dots + a{nm} xm = b_n  where the coefficients  (for  from 1 to ,  fr...', 'offset': 43, 'length': 5}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '....:  a{11} x1 + a{12} x2 + \\dots + a{1m} xm \\equiv b1 \\pmod p a{21} x1 + a{22} x2 +...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'mod'}, {'value': 'pod'}, {'value': 'prod'}, {'value': 'plod'}, {'value': 'PMed'}, {'value': 'p mod'}]
Context :
{'text': '... a{12} x2 + \\dots + a{1m} xm \\equiv b1 \\pmod p a{21} x1 + a{22} x2 + \\dots + a{2m} x...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '...d p a{21} x1 + a{22} x2 + \\dots + a{2m} xm \\equiv b2 \\pmod p \\dots a{n1} x1 + a{n2...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'mod'}, {'value': 'pod'}, {'value': 'prod'}, {'value': 'plod'}, {'value': 'PMed'}, {'value': 'p mod'}]
Context :
{'text': '... a{22} x2 + \\dots + a{2m} xm \\equiv b2 \\pmod p \\dots a{n1} x1 + a{n2} x2 + \\dots + a...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'NM'}, {'value': 'no'}, {'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'NP'}, {'value': 'nu'}, {'value': 'Nam'}, {'value': 'um'}, {'value': 'NY'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'N'}, {'value': 'NB'}, {'value': 'NC'}, {'value': 'ND'}, {'value': 'NE'}, {'value': 'NF'}, {'value': 'NH'}, {'value': 'NJ'}, {'value': 'NR'}, {'value': 'NS'}, {'value': 'NT'}, {'value': 'NV'}, {'value': 'NW'}, {'value': 'NZ'}, {'value': 'Na'}, {'value': 'Nb'}, {'value': 'Nd'}, {'value': 'Ne'}, {'value': 'Ni'}, {'value': 'No'}, {'value': 'Np'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'em'}, {'value': 'm'}, {'value': 'n'}, {'value': 'ne'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'n m'}]
Context :
{'text': '...p \\dots a{n1} x1 + a{n2} x2 + \\dots + a{nm} xm \\equiv b_n \\pmod p  Gauss  Strictly...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '...ots a{n1} x1 + a{n2} x2 + \\dots + a{nm} xm \\equiv b_n \\pmod p  Gauss  Strictly spe...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'ban'}, {'value': 'Ben'}, {'value': 'bin'}, {'value': 'bun'}]
Context :
{'text': '...x1 + a{n2} x2 + \\dots + a{nm} xm \\equiv b_n \\pmod p  Gauss  Strictly speaking, the ...', 'offset': 43, 'length': 3}



Possible spelling mistake found
Replacements :
[{'value': 'mod'}, {'value': 'pod'}, {'value': 'prod'}, {'value': 'plod'}, {'value': 'PMed'}, {'value': 'p mod'}]
Context :
{'text': '...a{n2} x2 + \\dots + a{nm} xm \\equiv b_n \\pmod p  Gauss  Strictly speaking, the method...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'nth'}, {'value': 'Th'}]
Context :
{'text': '...sense, it behaves as if vector  was the -th column of matrix .  As a result, after ...', 'offset': 43, 'length': 3}



The verb 'will' requires the base form of the verb: "consist"
Replacements :
[{'value': 'consist'}]
Context :
{'text': '... step, the first column of matrix  will consists of  on the first row, and  in other row...', 'offset': 43, 'length': 8}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...ed scheme left out many details. At the th step, if  is zero, we cannot apply dire...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...w: find one row of the matrix where the th column is non-zero, and then swap the t...', 'offset': 43, 'length': 2}



Possible agreement error. The noun implementation seems to be countable; consider using: "many implementations".
Replacements :
[{'value': 'many implementations'}]
Context :
{'text': '...swapping rows is much easier to do.  In many implementation, when , you can see people still swap t...', 'offset': 43, 'length': 19}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...hen , you can see people still swap the th row with some pivoting row, using some ...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...In these cases, the pivoting element in th step may not be found. This means that ...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...ay not be found. This means that on the th column, starting from the current line,...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '... subsequent variables and just skip the th column (this is equivalent to removing ...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...umn (this is equivalent to removing the th column of the matrix).  So, some of the...', 'offset': 43, 'length': 2}



Consider using "some".
Replacements :
[{'value': 'some'}]
Context :
{'text': '...ving the th column of the matrix).  So, some of the variables in the process can be found t...', 'offset': 43, 'length': 11}



The pronoun 'they' must be used with a non-third-person form of a verb: "satisfy"
Replacements :
[{'value': 'satisfy'}]
Context :
{'text': '...n to the original SLAE to check if they satisfies.  Implementation  Following is an imple...', 'offset': 43, 'length': 9}



Possible spelling mistake found
Replacements :
[{'value': 'Gauss'}]
Context :
{'text': '...rent column.  The input to the function gauss is the system matrix . The last column ...', 'offset': 43, 'length': 5}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...nt. In this implementation, the current th line is not divided by  as described ab...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '... matrix (though apparently dividing the th line can help reducing errors). After f...', 'offset': 43, 'length': 2}



The verb 'help' is used with infinitive: "to reduce" or "reduce".
Replacements :
[{'value': 'to reduce'}, {'value': 'reduce'}]
Context :
{'text': '...pparently dividing the th line can help reducing errors). After finding a solution, it i...', 'offset': 43, 'length': 8}



The verb 'can' requires the base form of the verb: "use"
Replacements :
[{'value': 'use'}]
Context :
{'text': '...lving SLAE in some module, we can still used the described algorithm. However, in ca...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'bit wise'}]
Context :
{'text': '...elimination much more effectively using bitwise operations and C++ bitset data types:  ...', 'offset': 43, 'length': 7}



Possible spelling mistake found
Replacements :
[{'value': 'BITNET'}, {'value': 'bit set'}]
Context :
{'text': '...tively using bitwise operations and C++ bitset data types:  Since we use bit compress,...', 'offset': 43, 'length': 6}



If this is used as a verb, it usually requires the infinitive: "to pivot".
Replacements :
[{'value': 'to pivot'}]
Context :
{'text': '... about different heuristics of choosing pivoting row  There is no general rule for what ...', 'offset': 43, 'length': 8}



Possible spelling mistake found
Replacements :
[{'value': 'among st'}]
Context :
{'text': '...ing" - where the pivoting row is search amongst all elements of the whose submatrix (fr...', 'offset': 43, 'length': 7}



Possible spelling mistake found
Replacements :
[{'value': 'Spot'}]
Context :
{'text': '...in the first step.  Practice Problems   Spoj - Xor maximisation Codechef - Knight Mo...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'maximization'}]
Context :
{'text': '...t step.  Practice Problems   Spoj - Xor maximisation Codechef - Knight Moving Lightoj - Grap...', 'offset': 43, 'length': 12}



Possible spelling mistake found
Replacements :
[{'value': 'Light'}, {'value': 'Lift'}, {'value': 'Lights'}, {'value': 'Lifted'}, {'value': 'Lighter'}, {'value': 'Lifts'}, {'value': 'Lightly'}, {'value': 'Lighted'}, {'value': 'Lighten'}, {'value': 'Lifter'}, {'value': 'Liftoff'}, {'value': 'Righto'}]
Context :
{'text': '...r maximisation Codechef - Knight Moving Lightoj - Graph Coloring  ', 'offset': 43, 'length': 7}
```
Additional Info : Pull Request Merged

***

Counter : 10  
Github URL : [https://github.com/e-maxx-eng/e-maxx-eng](https://github.com/e-maxx-eng/e-maxx-eng)  
Translation project page : Github Only  
Bug Description : Grammar error (`maximisation` should be `Maximization`)  
Command : `langTool check en-US linear-system-gauss.md`  
Output :
```
Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '...m:  a{11} x1 + a{12} x2 + \\dots + a{1m} xm = b1 a{21} x1 + a{22} x2 + \\dots + a{2m...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '... b1 a{21} x1 + a{22} x2 + \\dots + a{2m} xm = b2 \\dots a{n1} x1 + a{n2} x2 + \\dots ...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'NM'}, {'value': 'no'}, {'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'NP'}, {'value': 'nu'}, {'value': 'Nam'}, {'value': 'um'}, {'value': 'NY'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'N'}, {'value': 'NB'}, {'value': 'NC'}, {'value': 'ND'}, {'value': 'NE'}, {'value': 'NF'}, {'value': 'NH'}, {'value': 'NJ'}, {'value': 'NR'}, {'value': 'NS'}, {'value': 'NT'}, {'value': 'NV'}, {'value': 'NW'}, {'value': 'NZ'}, {'value': 'Na'}, {'value': 'Nb'}, {'value': 'Nd'}, {'value': 'Ne'}, {'value': 'Ni'}, {'value': 'No'}, {'value': 'Np'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'em'}, {'value': 'm'}, {'value': 'n'}, {'value': 'ne'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'n m'}]
Context :
{'text': '...2 \\dots a{n1} x1 + a{n2} x2 + \\dots + a{nm} xm = b_n  where the coefficients  (for...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '...ots a{n1} x1 + a{n2} x2 + \\dots + a{nm} xm = b_n  where the coefficients  (for  fr...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'ban'}, {'value': 'Ben'}, {'value': 'bin'}, {'value': 'bun'}]
Context :
{'text': '...{n1} x1 + a{n2} x2 + \\dots + a{nm} xm = b_n  where the coefficients  (for  from 1 t...', 'offset': 43, 'length': 3}



This sentence does not start with an uppercase letter
Replacements :
[{'value': 'Where'}]
Context :
{'text': '...x1 + a{n2} x2 + \\dots + a{nm} xm = b_n  where the coefficients  (for  from 1 to ,  fr...', 'offset': 43, 'length': 5}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '....:  a{11} x1 + a{12} x2 + \\dots + a{1m} xm \\equiv b1 \\pmod p a{21} x1 + a{22} x2 +...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'mod'}, {'value': 'pod'}, {'value': 'prod'}, {'value': 'plod'}, {'value': 'PMed'}, {'value': 'p mod'}]
Context :
{'text': '... a{12} x2 + \\dots + a{1m} xm \\equiv b1 \\pmod p a{21} x1 + a{22} x2 + \\dots + a{2m} x...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '...d p a{21} x1 + a{22} x2 + \\dots + a{2m} xm \\equiv b2 \\pmod p \\dots a{n1} x1 + a{n2...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'mod'}, {'value': 'pod'}, {'value': 'prod'}, {'value': 'plod'}, {'value': 'PMed'}, {'value': 'p mod'}]
Context :
{'text': '... a{22} x2 + \\dots + a{2m} xm \\equiv b2 \\pmod p \\dots a{n1} x1 + a{n2} x2 + \\dots + a...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'NM'}, {'value': 'no'}, {'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'NP'}, {'value': 'nu'}, {'value': 'Nam'}, {'value': 'um'}, {'value': 'NY'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'N'}, {'value': 'NB'}, {'value': 'NC'}, {'value': 'ND'}, {'value': 'NE'}, {'value': 'NF'}, {'value': 'NH'}, {'value': 'NJ'}, {'value': 'NR'}, {'value': 'NS'}, {'value': 'NT'}, {'value': 'NV'}, {'value': 'NW'}, {'value': 'NZ'}, {'value': 'Na'}, {'value': 'Nb'}, {'value': 'Nd'}, {'value': 'Ne'}, {'value': 'Ni'}, {'value': 'No'}, {'value': 'Np'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'em'}, {'value': 'm'}, {'value': 'n'}, {'value': 'ne'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'n m'}]
Context :
{'text': '...p \\dots a{n1} x1 + a{n2} x2 + \\dots + a{nm} xm \\equiv b_n \\pmod p  Gauss  Strictly...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'km'}, {'value': 'FM'}, {'value': 'am'}, {'value': 'cm'}, {'value': 'mm'}, {'value': 'PM'}, {'value': 'pm'}, {'value': 'XML'}, {'value': 'um'}, {'value': 'gm'}, {'value': 'GM'}, {'value': 'AM'}, {'value': 'Am'}, {'value': 'BM'}, {'value': 'Cm'}, {'value': 'EM'}, {'value': 'Fm'}, {'value': 'HM'}, {'value': 'M'}, {'value': 'MM'}, {'value': 'NM'}, {'value': 'Pm'}, {'value': 'QM'}, {'value': 'Sm'}, {'value': 'TM'}, {'value': 'Tm'}, {'value': 'Wm'}, {'value': 'X'}, {'value': 'XL'}, {'value': 'XS'}, {'value': 'Xe'}, {'value': 'Xi'}, {'value': 'em'}, {'value': 'm'}, {'value': 'om'}, {'value': 'rm'}, {'value': 'x'}, {'value': 'xi'}, {'value': 'xv'}, {'value': 'xx'}, {'value': 'x m'}]
Context :
{'text': '...ots a{n1} x1 + a{n2} x2 + \\dots + a{nm} xm \\equiv b_n \\pmod p  Gauss  Strictly spe...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'ban'}, {'value': 'Ben'}, {'value': 'bin'}, {'value': 'bun'}]
Context :
{'text': '...x1 + a{n2} x2 + \\dots + a{nm} xm \\equiv b_n \\pmod p  Gauss  Strictly speaking, the ...', 'offset': 43, 'length': 3}



Possible spelling mistake found
Replacements :
[{'value': 'mod'}, {'value': 'pod'}, {'value': 'prod'}, {'value': 'plod'}, {'value': 'PMed'}, {'value': 'p mod'}]
Context :
{'text': '...a{n2} x2 + \\dots + a{nm} xm \\equiv b_n \\pmod p  Gauss  Strictly speaking, the method...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'nth'}, {'value': 'Th'}]
Context :
{'text': '...sense, it behaves as if vector  was the -th column of matrix .  As a result, after ...', 'offset': 43, 'length': 3}



The verb 'will' requires the base form of the verb: "consist"
Replacements :
[{'value': 'consist'}]
Context :
{'text': '... step, the first column of matrix  will consists of  on the first row, and  in other row...', 'offset': 43, 'length': 8}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...ed scheme left out many details. At the th step, if  is zero, we cannot apply dire...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...w: find one row of the matrix where the th column is non-zero, and then swap the t...', 'offset': 43, 'length': 2}



Possible agreement error. The noun implementation seems to be countable; consider using: "many implementations".
Replacements :
[{'value': 'many implementations'}]
Context :
{'text': '...swapping rows is much easier to do.  In many implementation, when , you can see people still swap t...', 'offset': 43, 'length': 19}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...hen , you can see people still swap the th row with some pivoting row, using some ...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...In these cases, the pivoting element in th step may not be found. This means that ...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...ay not be found. This means that on the th column, starting from the current line,...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '... subsequent variables and just skip the th column (this is equivalent to removing ...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...umn (this is equivalent to removing the th column of the matrix).  So, some of the...', 'offset': 43, 'length': 2}



Consider using "some".
Replacements :
[{'value': 'some'}]
Context :
{'text': '...ving the th column of the matrix).  So, some of the variables in the process can be found t...', 'offset': 43, 'length': 11}



The pronoun 'they' must be used with a non-third-person form of a verb: "satisfy"
Replacements :
[{'value': 'satisfy'}]
Context :
{'text': '...n to the original SLAE to check if they satisfies.  Implementation  Following is an imple...', 'offset': 43, 'length': 9}



Possible spelling mistake found
Replacements :
[{'value': 'Gauss'}]
Context :
{'text': '...rent column.  The input to the function gauss is the system matrix . The last column ...', 'offset': 43, 'length': 5}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '...nt. In this implementation, the current th line is not divided by  as described ab...', 'offset': 43, 'length': 2}



Possible spelling mistake found
Replacements :
[{'value': 'Th'}, {'value': 'the'}, {'value': 'to'}, {'value': 'tho'}, {'value': 'oh'}, {'value': 'pH'}, {'value': 'TV'}, {'value': 'ta'}, {'value': 'thy'}, {'value': 'THC'}, {'value': 'ah'}, {'value': 'sh'}, {'value': 'eh'}, {'value': 'ts'}, {'value': 'uh'}, {'value': 'nth'}, {'value': 'TD'}, {'value': 'Ch'}, {'value': 'DH'}, {'value': 'H'}, {'value': 'NH'}, {'value': 'OH'}, {'value': 'Rh'}, {'value': 'T'}, {'value': 'TA'}, {'value': 'TB'}, {'value': 'TM'}, {'value': 'TN'}, {'value': 'TX'}, {'value': 'Ta'}, {'value': 'Tb'}, {'value': 'Tc'}, {'value': 'Te'}, {'value': 'Thu'}, {'value': 'Ti'}, {'value': 'Tl'}, {'value': 'Tm'}, {'value': 'Tu'}, {'value': 'Ty'}, {'value': 'ch'}, {'value': 'h'}, {'value': 'ht'}, {'value': 't'}, {'value': 'ti'}, {'value': 'tn'}, {'value': 'tr'}, {'value': 't h'}]
Context :
{'text': '... matrix (though apparently dividing the th line can help reducing errors). After f...', 'offset': 43, 'length': 2}



The verb 'help' is used with infinitive: "to reduce" or "reduce".
Replacements :
[{'value': 'to reduce'}, {'value': 'reduce'}]
Context :
{'text': '...pparently dividing the th line can help reducing errors). After finding a solution, it i...', 'offset': 43, 'length': 8}



The verb 'can' requires the base form of the verb: "use"
Replacements :
[{'value': 'use'}]
Context :
{'text': '...lving SLAE in some module, we can still used the described algorithm. However, in ca...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'bit wise'}]
Context :
{'text': '...elimination much more effectively using bitwise operations and C++ bitset data types:  ...', 'offset': 43, 'length': 7}



Possible spelling mistake found
Replacements :
[{'value': 'BITNET'}, {'value': 'bit set'}]
Context :
{'text': '...tively using bitwise operations and C++ bitset data types:  Since we use bit compress,...', 'offset': 43, 'length': 6}



If this is used as a verb, it usually requires the infinitive: "to pivot".
Replacements :
[{'value': 'to pivot'}]
Context :
{'text': '... about different heuristics of choosing pivoting row  There is no general rule for what ...', 'offset': 43, 'length': 8}



Possible spelling mistake found
Replacements :
[{'value': 'among st'}]
Context :
{'text': '...ing" - where the pivoting row is search amongst all elements of the whose submatrix (fr...', 'offset': 43, 'length': 7}



Possible spelling mistake found
Replacements :
[{'value': 'Spot'}]
Context :
{'text': '...in the first step.  Practice Problems   Spoj - Xor maximisation Codechef - Knight Mo...', 'offset': 43, 'length': 4}



Possible spelling mistake found
Replacements :
[{'value': 'maximization'}]
Context :
{'text': '...t step.  Practice Problems   Spoj - Xor maximisation Codechef - Knight Moving Lightoj - Grap...', 'offset': 43, 'length': 12}



Possible spelling mistake found
Replacements :
[{'value': 'Light'}, {'value': 'Lift'}, {'value': 'Lights'}, {'value': 'Lifted'}, {'value': 'Lighter'}, {'value': 'Lifts'}, {'value': 'Lightly'}, {'value': 'Lighted'}, {'value': 'Lighten'}, {'value': 'Lifter'}, {'value': 'Liftoff'}, {'value': 'Righto'}]
Context :
{'text': '...r maximisation Codechef - Knight Moving Lightoj - Graph Coloring  ', 'offset': 43, 'length': 7}
```
Additional Info : Pull Request Merged