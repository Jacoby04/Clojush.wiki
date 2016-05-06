# Palindrome and Reverse String Problem

[Initial Setup](#first) <br>
[With Integer Setup](#second) <br>
[With Character Setup](#third) <br>
[With Character Setup (w/o reverse)](#fourth) <br>
[With Character Setup (w/o eq/contains)](#fifth) <br>
[Final Thoughts of Palindrome](#sixth) <br>
[Reverse String (w/o "")](#seventh) <br>
[Reverse String (w/ "")](#eighth) <br>
[Reverse String (w/o exec_y)](#ninth)

This problem involves checking to see whether a string is a palindrome. We initially just allowed Clojush to use all its string functions to solve this problem, but this seems a little to easy with function such as string reverse and string contains. We are going to try exploring different parameters this time around. First, we'll look at adding in more stacks than it needs (such as integers). Second, we'll look into trying to solve this without the "easy" functions (likely using character operations).

*********************************************************************************************************

<a name="first"/>
## Initial Setup (1)

Knowing that the string stack has functions to easily solve this problem, we took a straight-forward approach to this problem initially.

### Inputs (Test Cases):
| Type | Data |
|---|---|
| Is | "racecar", "deleveled", " ", "godasadog", "", "!.!", "abcd efg gfe dcba", "poop", "121", "password12344321drowssap", "question?noitseuq", ".!ororo!.", "abcbabcbabcbabcbabcbaabcbabcbabcbabcbabcba", "no.on", "mark is a goober reboog a si kram", "succus", " clojush hsujolc ", ".?!?.", "19!91", "lastsal" |
| Is Not | "race car", "Not a palindrome.", "Potato", "google", "boulder", "abcd", "bB", "ca", "122", "password1234", "question?", ".ororo!", "How about we try a really long string?", "no.", "mark is a goober", "apples", " clojush ", ".?!", "19!", "last" |

### Error Function:

The error function we started with is simple. It returns an error of 1 if the actual value differs from the expected value, and it returns an error of 0 if they are the same.

### Stacks Included:

* boolean
* string
* exec

### Results (1 - "palindrome_1_1.txt"):

**Status**: Success.

**Generations**: 1

**Simplified Program**: `(in1 in1 string_reverse string_contains)`

**Program Size**: 5

### Results (2 - "palindrome_1_2.txt"):

**Status**: Success.

**Generations**: 10

**Simplified Program**: `(in1 in1 string_reverse string_contains)`

**Program Size**: 5

### Results (3 - "palindrome_1_3.txt"):

**Status**: Success.

**Generations**: 6

**Simplified Program**: `(exec_dup (string_reverse in1 string_contains))`

**Program Size**: 6

### Results (4 - "palindrome_1_4.txt"):

**Status**: Success.

**Generations**: 20

**Simplified Program**: `(in1 string_reverse in1 string_eq)`

**Program Size**: 5

### Results (5 - "palindrome_1_5.txt"):

**Status**: Success.

**Generations**: 5

**Simplified Program**: `(in1 in1 string_reverse string_contains)`

**Program Size**: 5

*********************************************************************************************************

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

**Simplified Program**: `(in1 in1 string_reverse string_eq)`

**Program Size**: 5

### Results (2 - "palindrome_2_2.txt"):

**Status**: Success.

**Generations**: 8

**Simplified Program**: `(in1 string_reverse in1 string_eq)`

**Program Size**: 5

### Results (3 - "palindrome_2_3.txt"):

**Status**: Success.

**Generations**: 20

**Simplified Program**: `(in1 in1 string_reverse string_contains)`

**Program Size**: 5

### Results (4 - "palindrome_2_4.txt"):

**Status**: Success.

**Generations**: 5

**Simplified Program**: `(in1 string_reverse in1 string_contains)`

**Program Size**: 5

### Results (5 - "palindrome_2_5.txt"):

**Status**: Success.

**Generations**: 6

**Simplified Program**: `(in1 string_reverse in1 string_eq)`

**Program Size**: 5

*********************************************************************************************************

<a name="third"/>
## With Character Setup (3)

In our attempt to make this problem less trivial, we thought about how this problem would really be posed to an interviewee. Often, they are asked to check if a string is a palindrome without using the built in string functions. To this end, we wanted to try to remove reverse, and see if we could evolve a program smart enough to reverse a string via character operations. In this setup, we tried simply removing the string stack an replacing it with the character stack. 

### Inputs (Test Cases):

Same as previous setup.

### Error Function:

Same as previous setup.

### Stacks Included:

* integer
* boolean
* character
* exec

### Results:

This setup ended up leading to 20 failed runs; none of the attempted programs generated were interesting by any means, so we will not clutter this document with them. Upon looking into it, we realized some operations used in the string stack were also required, but not being used (we needed to include the functions that use strings and characters). 

*********************************************************************************************************

<a name="fourth"/>
## With Character Setup (Without Reverse) (4)

Continuing with making the problem of non-trivial, we figured out how to remove the function doing the most work (string_reverse) while keeping the rest of the useful/necessary string functions included. Thus, we are running this similar to our second setup, but with character included and the string_reverse function excluded. We hope that this will allow us to evolve a way of solving this problem that involves character operations. Realistically, we don't believe we'll see a solution for the amount of time and resources we have for running this.

### Inputs (Test Cases):

Same as previous setup.

### Error Function:

Same as previous setup.

### Stacks Included:

* integer
* boolean
* character
* exec
* string (without `string_reverse`)

### Results:

The problem of evolving the process of reversing a string with character operations must be too challenging for Clojush to perform. The results of running the Palindrome problem as described here were no different than setup 3. Basically, the simplified function always consists of one or two commands that push a boolean value onto the boolean stack. Since our expected output is a boolean, half the tests will pass; this will be the best Clojush does, so it will survive until we run out of generations. We attempted this 10 times, and each attempt gave the same type of results. Thus, we have no working problem for Palindrome when the reverse process is meant to be done with character operations.

*********************************************************************************************************

<a name="fifth"/>
## With Character Setup (Without Eq/Contains) (5)

We are giving this problem one more whirl by just modifying stacks and functions used to make the problem more difficult. Like string_reverse making the problem trivial, string_eq/string_contains also make the problem far easier than it would be without. Instead of having Clojush evolve the string_reverse function, we will see if it can evolve some function to check strings for equality; we suspect this will need to happen with character operations. We would think this would be an easier, but still non-trivial, problem than reversing a string via character operations.

### Inputs (Test Cases):

Same as previous setup.

### Error Function:

Same as previous setup.

### Stacks Included:

* integer
* boolean
* character
* exec
* string (without `string_eq`, `string_contains`)

### Results:

Despite believing that this should be somewhat easier than reversing a string, Clojush still had no luck in generating a solution for this program. Basically, the results were the same for the last two setups. That is, once Clojush found programs that got half the test cases right (by putting a boolean on the boolean stack), it couldn't find anything better and got stuck on those. This has happened for the past 3 setups now. It was pretty clear why this would happen for the third setup (where no string stack operations were included). However, we would've thought that with the ability to make progress toward the solution, other programs would've been generated for setups 4 and 5. 


*********************************************************************************************************

<a name="sixth"/>
## Final Thoughts of Vanilla Palindrome

Perhaps more attempts/runs would eventually see Clojush generate a program initially that allows it to get out of the rut of getting stuck on single boolean resultant programs. Alternatively, this may suggest the need for a better error/fitness function. To counter this thought though, both FizzBuzz and Primality did fine with the same fitness function (just looking at boolean success/fail results). This implies that the learning curve that palindrome must overcome to start giving reasonable results and showing progress for the problem might just be too steep; that is, Palindrome has to do A LOT of work, relative to the other problems, just to start getting close to outputting a string again, much less the reversed string. As another thought, FizzBuzz seemed to do well, and it actually output a string, whereas Palindrome outputs a boolean. Perhaps the output itself has a bigger influence on Clojush's evolution than we knew of. As such, another next step should be trying to evolve a program that reverses a string and returns it rather than determining whether a string is a palindrome or not. Regardless, it seems challenging for Clojush to generate a program resembling a task sequence which turns a string into characters, reverses the characters, and then turns those back into a string. 

Our professor, Nic McPhee, mentioned that it might be good to include a lot of test cases that were shorter to help mitigate the problem of the initially steep learning curve (ie - strings that are two characters long). If we had more time to run more setups of vanilla Palindrome, this would be our next modification (likely to the setup lacking string_reverse). The idea behind this is that, by only having to figure out how to swap two character around, Clojush could learn the long, difficult process of converting a string to characters, reversing it, and converting it back, with less steps. Then, it might be able to generalize to larger strings. Thus, we speculate that a setup with test cases mostly of length 2, and some of length 3, would have more luck than the previous attempts without the easy string functions.

*********************************************************************************************************

# Reverse String

<a name="seventh"/>
## Initial Setup (1)
We are giving this problem a spin by reducing palindrome to reverse string. Since we saw that `reverse_string` was needed to solve palindrome, we want to attempt to evolve reverse string rather than palindrome. We do this because this will make it so Clojush cannot "cheat" by simply using a function that gives a single boolean to the boolean stack and calling it good (the expected output becomes a string rather than a boolean). 

For the initial setup, we do not include "" (empty string) in the test cases because we weren't sure initially how Push would handle the empty string.

### Inputs (Test Cases):

| Type | Data |
|---|---|
| Strings | "race car", "Not a palindrome.", "Potato", "google", "boulder", "abcd", "bB", "ca", "122", "password1234", "question?", ".ororo!", "How about we try a really long string?", "no.", "reboog a si kram", "apples", " clojush ", ".?!", "19!", "last", "racecar", "a", "be", "but", "cars", "Jacob", "Mark", "Maggie", "zttub", "dumd" |

### Error Function:

Same as palindrome setup.

### Stacks Included:

* integer
* boolean
* character
* exec
* string (without `string_reverse`)

### Successful Results:

The results were interesting in that all truly successful results used the function `exec_y`, which recursively runs forever in these solutions. The overall solutions use `in1` and `string_parse_to_chars` to take the given input and parse each character of the string onto the string stack, essentially backwards. From there, they use `exec_y` combined with `string_concat` to recombine the string in reverse.

### Results (1 - "reverse_1_1.txt"):

**Generations**: 242

**Simplified Program**: `(exec_rot (exec_y string_concat) integer_yankdup (in1 string_parse_to_chars))`

**Program Size**: 9

### Results (2 - "reverse_1_2.txt"):

**Generations**: 33

**Simplified Program**: `(in1 string_parse_to_chars exec_y string_concat)`

**Program Size**: 5

### Results (3 - "reverse_1_5.txt"):

**Generations**: 342

**Simplified Program**: `(integer_fromchar integer_gt in1 string_rest string_rest string_rest string_swap string_rest string_concat string_rest integer_fromboolean string_rest string_concat string_rest string_rest string_concat string_rest string_swap string_rest string_rest string_concat string_rest string_rest string_rest string_swap string_rest string_rest string_concat string_rest in1 string_parse_to_chars exec_do*count (exec_y (exec_y (exec_y string_concat))))`

**Program Size**: 40

*********************************************************************************************************

<a name="eighth"/>
## With Empty String Setup (2)

For the second setup, the only thing we change is adding the empty string as a test case.

### Inputs (Test Cases):

| Type | Data |
|---|---|
| Strings | "race car", "Not a palindrome.", "Potato", "google", "boulder", "abcd", "bB", "ca", "122", "password1234", "question?", ".ororo!", "How about we try a really long string?", "no.", "reboog a si kram", "apples", " clojush ", ".?!", "19!", "last", "racecar", "a", "be", "but", "cars", "Jacob", "Mark", "Maggie", "zttub", "dumd", "" |

### Error Function:

Same as previous setup.

### Stacks Included:

Same as previous setup.

### Successful Results:

These are not noticeably different from the previous setup's successful results (see note below for exception). Thus, it seems Clojush and Push handled the empty string gracefully.

### Results (1 - "reverse_2_2.txt"):

**Generations**: 67

**Simplified Program**: `(in1 string_parse_to_chars exec_s () (exec_y string_concat) (exec_s integer_gt () in1 string_replace))`

**Program Size**: 14

### Results (2 - "reverse_2_4.txt"):

**Generations**: 75

**Simplified Program**: `(in1 exec_s string_parse_to_chars exec_shove (exec_dup (string_concat string_concat string_concat string_concat string_concat string_concat string_concat string_concat string_concat) string_concat) exec_swap string_swap in1)`

**Program Size**: 21

**Notes**: This solution was interesting in that it wasn't actually a solution. It works for shorter strings, but uses a set number of `string_concat` to combine the characters from the parsed input string rather than looping with `exec_y`.

*********************************************************************************************************

<a name="ninth"/>
## Reverse String (without `exec_y`) (3)

We saw in the last setup that `exec_y` is aggressive in recursion, so we wanted to attempt to create a finite running program rather than infinite. To do this, we still use the exec stack, but remove the function `exec_y`.

### Inputs (Test Cases):

Same as previous setup.

### Error Function:

Same as previous setup.

### Stacks Included:

* integer
* boolean
* character
* exec (without `exec_y`)
* string (without `string_reverse`)

### Successful Results:

Once again, we saw some "successful" programs be generated for the reverse problem. However, none of the solutions for the problem were ideal. One of the attempts used exec_s (likely replacing exec_y from before) and recursed infinitely. However, it gave the correct reversed string by the end of the generation it was cut off at. For large enough strings, it would not get done if steps cut it off though. The other attempts worked similarly to ones we saw before that used string_concat a large number of times. However, these do not work for large strings as there is a finite number of them. For the sake of continuity, we will post these results here.

### Results (1 - "reverse_3_2.txt"):

**Generations**: 135

**Simplified Program**: `(in1 string_parse_to_chars in1 in1 string_replacefirst exec_s () string_concat (exec_s () string_concat))`

**Program Size**: 13

### Results (2 - "reverse_3_3.txt"):

**Generations**: 50

**Simplified Program**: `(in1 string_parse_to_chars exec_dup (string_concat string_concat string_concat) exec_dup (string_concat string_concat exec_dup (string_concat string_concat string_concat string_concat) string_concat string_concat string_concat string_concat) string_concat string_concat string_concat in1 string_dup string_rot)`

**Program Size**: 28

### Results (3 - "reverse_3_5.txt"):

**Generations**: 89

**Simplified Program**: `(in1 string_parse_to_chars string_concat exec_s integer_min () (string_concat string_concat string_concat string_concat string_concat string_concat string_concat string_concat string_concat string_concat string_concat string_concat string_concat string_concat) string_concat string_concat string_concat string_concat string_concat string_concat string_concat string_concat in1 in1 string_replace)`

**Program Size**: 33



********************************************************************
Research/Project done by: Maggie Casale, Mark Lehet, Jacob Opdahl