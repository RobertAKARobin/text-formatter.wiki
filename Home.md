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

Block
```
#   h1
##  h2
### h3
####    h4
#####   h5
######  h6
```

Section / flag
```
--
1.
a.
A.
i.
I.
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

--Do this
- Do that
- Do the other thing in
  --Step 1
  - Step 2
  -/
Then you're done.
  --This list has 1 step.
  -/
-/

1.Reduce
- Reuse
- Recycle
-/
```