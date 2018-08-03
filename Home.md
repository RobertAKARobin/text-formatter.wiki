Inline
```
**  b
__  u
//  i
~~  s
==  mark
``  code
''  q
```

Inline with attributes
```
[text](href)  a
![text](src)  img
```

Block
```
#   h1
##  h2
### h3
####    h4
#####   h5
######  h6
```

No content
```
---  hr
```

Section / flag
```
[-
[1.
[a.
[A.
[i.
[` code
[" quote
[=(\s*)(?=|) table/tr
```

Flag-contingent blocks
```
|   td
|#  th
-   li
|=(\s*)(?=|) tr/td
```

Tables
```
[= #Name|#Age|#Location
|=|Bilbo|111|Hobbiton
|=|Frodo|50|Shire
/]

[=
|#Name
|#Age
|#Location
|=
|Bilbo
|111
|Hobbiton
|=
|Frodo
|50
|Shire
/]

[=
|#Name
|#Age|#Location|=
|Bilbo|111
|Hobbiton|=|Frodo|50|Shire /]
 
[=|Bilbo|111
|Hobbiton|=|Frodo|50|Shire
/]

[= |#Name|#Age|#Location|=|Bilbo|111|Hobbiton|=|Frodo|50|Shire /]
```

Scratchpad
```
# THE US Constitution

## Article I
### Section A

We the people shall:

[-Do this
- Do that
- Do the other thing
/]

In this order:
[   1.The first
    - The second
        [- Sub /]
    - The third
/]
```

* Line 1
* Line 2
* Line 3  
Also line 3  
Also also line 3
  1. Sub 1
  - Sub 2
  - Sub 3  
    Also sub 3  
???
