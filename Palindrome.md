# Palindrome Problem

[Initial Setup](#first) <br>
[With Integer Setup](#second) 

This problem involves checking to see whether a string is a palindrome. We initially just allowed Clojush to use all its string functions to solve this problem, but this seems a little to easy with function such as string reverse and string contains. We are going to try exploring different parameters this time around. First, we'll look at adding in more stacks than it needs (such as integers). Second, we'll look into trying to solve this without the "easy" functions (likely using character operations).

<a name="first"/>
## Initial Setup (1)

Knowing that the string stack has functions to easily solve this problem, we took a straight-forward approach to this problem initially.

### Inputs (Test Cases):
* ["race car"]
* ["Not a palindrome."]
* ["Potato"]
* ["google"]
* ["boulder"]
* ["abcd"]
* ["bB"]
* ["ca"]
* ["122"]
* ["password1234"]
* ["question?"]
* [".ororo!"]
* ["How about we try a really long string?"]
* ["no."]
* ["mark is a goober"]
* ["apples"]
* [" clojush "]
* [".?!"]
* ["19!"]
* ["last"]
* ["racecar"]
* ["deleveled"]
* [" "]
* ["godasadog"]
* [""]
* ["!.!"]
* ["abcd efg gfe dcba"]
* ["poop"]
* ["121"]
* ["password12344321drowssap"]
* ["question?noitseuq"]
* [".!ororo!."]
* ["abcbabcbabcbabcbabcbaabcbabcbabcbabcbabcba"]
* ["no.on"]
* ["mark is a goober reboog a si kram"]
* ["succus"]
* [" clojush hsujolc "]
* [".?!?."]
* ["19!91"]
* ["lastsal"]

### Error Function:

The error function we started with is simple. It returns an error of 1 if the actual value differs from the expected value, and it returns an error of 0 if they are the same.

### Stacks Included:

* boolean
* string
* exec

### Results (1 - "palindrome_1_1.txt"):

**Status**: Success.

**Generations**: 1

**Simplified Program**: (in1 in1 string_reverse string_contains)

**Program Size**: 5

### Results (2 - "palindrome_1_2.txt"):

**Status**: Success.

**Generations**: 10

**Simplified Program**: (in1 in1 string_reverse string_contains)

**Program Size**: 5

### Results (3 - "palindrome_1_3.txt"):

**Status**: Success.

**Generations**: 6

**Simplified Program**: (exec_dup (string_reverse in1 string_contains))

**Program Size**: 6

### Results (4 - "palindrome_1_4.txt"):

**Status**: Success.

**Generations**: 20

**Simplified Program**: (in1 string_reverse in1 string_eq)

**Program Size**: 5

### Results (5 - "palindrome_1_5.txt"):

**Status**: Success.

**Generations**: 5

**Simplified Program**: (in1 in1 string_reverse string_contains)

**Program Size**: 5



<a name="second"/>
## With Integer Setup (2)

This time, we are including a stack that should be entirely unnecessary when the easy string operations are included to see if it can still figure things out.

### Inputs (Test Cases):

Same as previous setup.

### Error Function:

Same as previous setup.

### Stacks Included:

* integer
* boolean
* string
* exec

### Results (1 - "palindrome_2_1.txt"):

**Status**: Success.

**Generations**: 25

**Simplified Program**: (in1 in1 string_reverse string_eq)

**Program Size**: 5

### Results (2 - "palindrome_2_2.txt"):

**Status**: Success.

**Generations**: 8

**Simplified Program**: (in1 string_reverse in1 string_eq)

**Program Size**: 5

### Results (3 - "palindrome_2_3.txt"):

**Status**: Success.

**Generations**: 20

**Simplified Program**: (in1 in1 string_reverse string_contains)

**Program Size**: 5

### Results (4 - "palindrome_2_4.txt"):

**Status**: Success.

**Generations**: 5

**Simplified Program**: (in1 string_reverse in1 string_contains)

**Program Size**: 5

### Results (5 - "palindrome_2_5.txt"):

**Status**: Success.

**Generations**: 6

**Simplified Program**: (in1 string_reverse in1 string_eq)

**Program Size**: 5



