## Two Sum
**The difference between & and && in Java (the same applies to | and ||)**

& and | are just logical operators, while && and || are conditional logical operators, 

`if(bool1 && bool2 && bool3) {`

will skip bool2 and bool3 if bool1 is false,

`if(bool1 & bool2 & bool3) {`

will evaluate all conditions regardless of their values.

**Short-Circuiting** 

Java (similar to other mainstream languages) uses lazy evaluation short-circuiting which means it evaluates as little as possible.

This means that the following code is completely safe:

if(p != null && p.getAge() > 10)
Also, a || b never evaluates b if a evaluates to true.