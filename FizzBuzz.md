# Fizzbuzz Problem

[Initial Setup](#first) <br>
[Basic Person Setup](#second) <br>
[Simple Setup](#third) <br>
[Final Thoughts](#fourth)

This problem typically involves going through an array of integers and printing the integers. However, we will only work with a single integer input to simplify the problem. If the integer is divisible by 3, print “Fizz” instead. If divisible by 5, print “Buzz” instead. If divisible by 3 and 5, print “FizzBuzz” instead. If not divisible by any of those, print "x" where x is the integer.

*********************************************************************************************************

<a name="first"/>
## Initial Setup (1)

Without understanding a whole lot about what is happening under the hood with Clojush, we got the Fizzbuzz problem set up such that we could start trying to generate programs to solve the problem.

### Inputs (Test Cases):
| Type | Data |
|---|---|
| Fizz | 3, 6, 9, 12, 18, 21, 24, 27, 69, 99 |
| Buzz | 5, 10, 20, 25, 100, 125 |
| FizzBuzz | 15, 30, 150, 210, 225 |
| Nope | 1, 2, 4, 7, 11, 13, 14, 16, 17, 22, 28, 29, 101, 1007, 511, 613, 704, 89, 91, 707, 623 |

### Error Function:

The error function we started with is simple. It returns an error of 1 if the actual value differs from the expected value, and it returns an error of 0 if they are the same.

### Stacks Included:

* integer
* boolean
* string
* exec

### Other Pieces Included:

**Constants** - 3, 5, 15, "Fizz", "Buzz", "FizzBuzz"

Also included is a function that randomly generates integers between 0 and 99 inclusive.

### Results (1 - "firstattempt.txt"):

**Status**: Succeeded in making program.

**Generations**: 250

**Simplified Program**: `(5 16 string_emptystring in1 string_yankdup 15 string_stackdepth in1 "Fizz" integer_swap 16 15 string_stackdepth in1 "Fizz" integer_rot boolean_rot integer_mod boolean_yankdup string_eq string_eq exec_yank string_replacefirst exec_do*range ("Buzz" string_replacefirst "Fizz") "FizzBuzz" integer_eq 15 string_yank integer_fromboolean 3 integer_dec exec_while boolean_stackdepth 16 string_stackdepth integer_rot in1 exec_while boolean_frominteger string_frominteger)`

**Program Size**: 45

### Results (2 - "fizzbuzz_1_2.txt"):

**Status**: Success.

**Generations**: 247

**Simplified Program**: `(in1 in1 integer_mult 15 integer_mod exec_shove ("Buzz" in1 integer_eq exec_if () string_contains "FizzBuzz" "Fizz") integer_flush exec_stackdepth "Fizz" integer_gte exec_yank integer_max integer_min string_replace string_replace in1 string_replace string_frominteger)`

**Program Size**: 28

### Results (3 - "fizzbuzz_1_3.txt"):

**Status**: Failed to generate program.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `(in1 in1 integer_mult 15 integer_mod exec_shove ("Buzz" in1 integer_eq exec_if () string_contains "FizzBuzz" "Fizz") integer_flush exec_stackdepth "Fizz" integer_gte exec_yank integer_max integer_min string_replace string_replace in1 string_replace string_frominteger)`

**Program Size**: 60 

**Errors**: [0 0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 0 1 0 0 0 0 0 0 0 0 0 0]

**Total Errors**: 3

### Results (4 - "fizzbuzz_1_4.txt"):

**Status**: Success.

**Generations**: 425

**Simplified Program**: `(exec_stackdepth in1 in1 in1 string_frominteger integer_mult integer_swap integer_yankdup integer_add 15 string_dup "Fizz" string_rot string_dup "Buzz" "Fizz" integer_mod string_rot exec_stackdepth exec_stackdepth string_yankdup "Fizz" "Buzz" exec_stackdepth string_yankdup string_yankdup exec_s "Fizz" boolean_yankdup ("FizzBuzz" string_rot) string_yank)`

**Program Size**: 34

### Results (5 - "fizzbuzz_1_5.txt"):

**Status**: Failed.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `(string_stackdepth string_emptystring integer_lte integer_empty exec_stackdepth "Fizz" exec_y (in1 in1 string_rot integer_pop "Fizz" exec_y (in1 exec_do*times (exec_do*while (3) exec_dup (integer_gt exec_yank integer_shove in1 boolean_eq integer_div exec_yank integer_eq string_replacefirst boolean_not in1 "Buzz" string_emptystring 12 string_yank string_yankdup exec_yank boolean_not integer_fromstring in1 "Buzz" "Buzz" string_replace string_replacefirst exec_yank string_stackdepth exec_yank boolean_and in1 "Buzz" string_emptystring string_frominteger)))))`

**Program Size**: 56 

**Errors**: [0 0 0 0 0 0 1 0 0 0 0 0 0 1 0 0 1 0 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 1 0 0 0 0 1 0 0 0]

**Total Errors**: 8

### Results (6 - "fizzbuzz_1_6.txt"):

**Status**: Failed.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `("Buzz" string_split exec_if (in1 in1 string_empty in1 boolean_or exec_shove () exec_shove () exec_yankdup boolean_invert_first_then_and) (string_dup) exec_yank integer_add in1 exec_yankdup "FizzBuzz" in1 exec_do*range () exec_yank exec_empty string_swap exec_shove () string_length exec_shove () in1 exec_stackdepth integer_div exec_yank integer_dup boolean_invert_second_then_and in1 exec_do*range () string_frominteger "Buzz" boolean_stackdepth 6 boolean_stackdepth boolean_swap in1 5 exec_shove () exec_yank in1 "Fizz" exec_do*times string_rot)`

**Program Size**: 59

**Errors**: [0 0 0 0 0 0 0 1 0 0 1 0 0 0 1 1 1 1 0 0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0]

**Total Errors**: 7

### Results (7 - "fizzbuzz_1_7.txt"):

**Status**: Failed.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `(integer_flush "Buzz" integer_gt integer_shove boolean_empty "FizzBuzz" "Buzz" 19 18 integer_stackdepth in1 exec_yankdup integer_inc 18 string_split in1 exec_yankdup exec_do*times (integer_flush) integer_div "Fizz" 3 integer_pop string_contains boolean_stackdepth boolean_dup "Fizz" string_yank integer_flush "Fizz" exec_do*range (in1 integer_rot exec_do*while (exec_yankdup) exec_do*times (integer_fromstring integer_flush) exec_do*times (exec_yank) boolean_rot in1 integer_swap string_frominteger exec_do*range (boolean_shove)))`

**Program Size**: 53

**Errors**: [0 0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 1 0 0 1 0 0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0]

**Total Errors**: 4

### Results (8 - "fizzbuzz_1_8.txt"):

**Status**: Success.

**Generations**: 551

**Simplified Program**: `(in1 in1 in1 in1 exec_eq integer_fromboolean in1 in1 in1 "Buzz" exec_yank "FizzBuzz" exec_yank string_yank string_length integer_mod string_yankdup integer_fromboolean exec_dup (exec_yank exec_s (integer_yank integer_mult 15 string_dup) () (exec_dup (in1 exec_yank integer_empty "Fizz" in1 string_frominteger))))`

**Program Size**: 38

### Results (9 - "fizzbuzz_1_9.txt"):

**Status**: Success.

**Generations**: 613

**Simplified Program**: `(in1 string_frominteger "Buzz" 5 string_yankdup in1 84 in1 2 integer_inc integer_mod integer_mod string_yankdup in1 4 integer_inc integer_mod integer_mod string_yank "Buzz" "FizzBuzz" exec_do*range () string_emptystring string_replace "Fizz" 3 integer_mod string_yankdup)`

**Program Size**: 30

### Results (10 - "fizzbuzz_1_10.txt"):

**Status**: Failed.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `(5 exec_do*range in1 in1 exec_stackdepth exec_yankdup integer_mod in1 string_fromboolean in1 integer_mult string_split 15 integer_mod 5 integer_yankdup in1 in1 string_contains integer_gt "Fizz" integer_rot in1 "Buzz" string_frominteger integer_shove exec_do*count (boolean_and string_yank integer_yankdup))`

**Program Size**: 51

**Errors**: [0 0 0 0 0 0 1 0 0 0 0 0 0 1 0 0 0 0 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0]

**Total Errors**: 5

*********************************************************************************************************

<a name="second"/>
## Basic Person Setup (2)

Now that we know Clojush can generate solution programs to the Fizzbuzz problem, we want to give Clojush less to go on. Specifically, we are only going to provide constants that a person would primarily have on their mind when first thinking about this problem. To this end, we will provide 3, 5, "Fizz", and "Buzz". A person who was told about these problems would know to use all these, so it seems reasonable to hand these to Clojush to work with. Clojush will have to evolve "FizzBuzz" on its own, which it can do since it has a string concatenation function in its arsenal. 15 was provided before out of convenience because if something is divisible by 3 and 5, it is divisible by 15.

We also made the change of removing the random number generator. When we ourselves first conceived of solving the problem, we had no ideas of needing numbers other than the constants provided and the input; we didn't think there was a need to introduce other numbers. Thus, we won't give it to Clojush.

### Inputs (Test Cases):

These are the same as in the previous setup since they seemed to work reasonably well. Additionally, this allows us to isolate our changes we are examining.

### Error Function:

Same as the previous setup.

### Stacks Included:

Same as the previous setup.

### Other Pieces Included:

**Constants** - 3, 5, "Fizz", "Buzz"

### Results (1 - "fizzbuzz_2_1.txt"):

**Status**: Success.

**Generations**: 776

**Simplified Program**: `(in1 in1 integer_mult string_concat integer_empty exec_stackdepth integer_mod integer_yank exec_stackdepth "Buzz" boolean_yank integer_mod integer_empty "Fizz" integer_gte "Fizz" "Buzz" exec_rot (integer_mod integer_empty "Fizz" integer_gte string_rot "Au>z") (exec_rot (integer_mod exec_stackdepth exec_do*range (in1 string_frominteger) "NiNz" "Fizz" integer_dup "Buzz" boolean_pop integer_eq boolean_empty string_concat "Fizz" string_reverse string_yankdup integer_dec) () ()) ())`

**Program Size**: 50

### Results (2 - "fizzbuzz_2_2.txt"):

**Status**: Failed.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `(in1 string_stackdepth in1 string_frominteger "Fizz" string_frominteger in1 5 string_emptystring integer_mod string_length in1 3 integer_mod exec_do*while (integer_mod "Buzz" string_yankdup in1 integer_mult exec_yankdup string_rot) integer_swap integer_mod string_length in1 string_frominteger integer_min boolean_eq string_replacefirst integer_lte boolean_rot "Fizz" boolean_or "Fizz" exec_yankdup integer_fromstring string_length)`

**Program Size**: 45

**Errors**: [0 0 0 0 0 0 1 0 0 0 0 0 0 1 0 0 0 0 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0]

**Total Errors**: 5

### Results (3 - "fizzbuzz_2_3.txt"):

**Status**: Failed.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `(string_rest boolean_flush "Buzz" string_yank integer_lt in1 in1 in1 3 string_flush integer_mod in1 boolean_stackdepth in1 boolean_stackdepth exec_pop boolean_or string_empty string_flush integer_shove string_split string_empty string_frominteger integer_pop boolean_stackdepth string_frominteger 5 integer_mod exec_while ("Buzz" exec_noop exec_yank exec_if () (exec_y (boolean_shove string_butlast exec_yank exec_if () (integer_gt in1 string_frominteger exec_y (integer_yankdup in1 string_frominteger in1 "Fizz" string_yankdup))))))`

**Program Size**: 58

**Errors**: [0 0 0 0 0 0 1 0 0 0 0 0 0 1 0 0 0 0 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0]

**Total Errors**: 5

### Results (4 - "fizzbuzz_2_4.txt"):

**Status**: Failed.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `(boolean_rot string_stackdepth integer_dup in1 string_frominteger exec_do*while (integer_lte exec_s (in1) (integer_add) (exec_yankdup exec_yankdup boolean_eq exec_yankdup exec_s () (integer_max boolean_eq string_butlast) (exec_dup ("Fizz" "Buzz" string_concat integer_div exec_empty integer_dec)) string_dup "Buzz" in1) exec_rot (exec_noop string_frominteger in1 "Fizz" integer_flush exec_s () in1 (string_frominteger () integer_gte boolean_swap exec_while (integer_inc exec_flush))) () ()))`

**Program Size**: 61

**Errors**: [1 0 0 0 1 0 0 1 0 0 0 1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 0 0]

**Total Errors**: 6

### Results (5 - "fizzbuzz_2_5.txt"):

**Status**: Failed.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `(integer_eq exec_dup (exec_do*while (exec_yankdup boolean_shove boolean_invert_second_then_and string_flush integer_yankdup integer_min integer_gte exec_do*while (string_split exec_do*while (string_yank integer_lt exec_do*while (in1 in1 "Fizz" exec_if (exec_yank integer_rot string_frominteger integer_gt integer_empty integer_lte string_shove) (integer_pop) "Buzz") string_concat "Fizz" exec_s (boolean_invert_first_then_and boolean_flush string_frominteger boolean_swap integer_empty string_split string_shove) (boolean_rot) (integer_dec) string_shove string_eq boolean_swap boolean_xor string_pop 3 boolean_swap) boolean_empty))))`

**Program Size**: 60

**Errors**: [0 0 0 0 0 0 1 1 0 0 0 0 0 0 0 0 1 0 1 1 1 0 0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0]

**Total Errors**: 7

*********************************************************************************************************

<a name="third"/>
## Simple Setup (3)

While we are running our Basic Person Setup, we will also look into another setup. For this one, we will be looking at a more "bare-bones" state of the world. We will re-introduce the random number generator from the initial setup, but we will stop handing Clojush any numeric constants. In other words, it will have to figure out for itself what numbers to check for divisibility. Because we feel it would take forever to generate the random strings, we will still hand Clojush "Fizz" and "Buzz"; removing these could be an exercise for the reader.

### Inputs (Test Cases):

Same as the previous setup.

### Error Function:

Same as the previous setup.

### Stacks Included:

Same as the previous setup.

### Other Pieces Included:

**Constants** - "Fizz", "Buzz"

Also included is a function that randomly generates integers between 0 and 99 inclusive.

### Results (1 - "fizzbuzz_3_1.txt"):

**Status**: Failed.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `(string_rot in1 integer_dup string_frominteger string_substring string_replace integer_dup exec_rot (string_frominteger 28 in1 string_frominteger integer_div) ("Fizz" integer_sub exec_shove () boolean_empty boolean_not) ("Fizz" string_rot string_empty) string_swap "Buzz" integer_inc "Fizz" boolean_stackdepth integer_empty "Buzz" boolean_frominteger boolean_stackdepth boolean_not integer_min integer_shove exec_empty exec_empty exec_k (8 string_concat exec_dup (in1 string_swap exec_yankdup string_shove string_rot exec_when () string_stackdepth)) ())`

**Program Size**: 55

**Errors**: [1 0 0 0 0 1 0 1 0 0 0 1 1 0 0 0 0 0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 0 0 0]

**Total Errors**: 7

### Results (2 - "fizzbuzz_3_2.txt"):

**Status**: Failed.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `(exec_yank integer_stackdepth string_dup integer_stackdepth boolean_stackdepth integer_stackdepth string_swap exec_stackdepth boolean_and exec_stackdepth string_split in1 string_empty string_parse_to_chars "Fizz" string_stackdepth integer_dup integer_swap exec_do*times ("Buzz" string_concat in1 in1 string_take) string_frominteger integer_empty exec_do*range (exec_dup (integer_empty exec_yankdup integer_pop string_shove "Fizz" boolean_stackdepth string_yankdup exec_eq integer_pop string_rot integer_max boolean_xor) integer_lt string_yankdup integer_sub "Buzz" exec_do*times ("Buzz" in1 string_frominteger 46)))`

**Program Size**: 54

**Errors**: [1 1 1 0 0 1 0 1 0 0 0 1 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 0 0 0 0 0 0 0 0]

**Total Errors**: 8

### Results (3 - "fizzbuzz_3_3.txt"):

**Status**: Success.

**Generations**: 849

**Simplified Program**: `(integer_fromboolean in1 boolean_stackdepth boolean_or in1 integer_stackdepth integer_mod in1 string_empty in1 string_empty string_frominteger integer_dup integer_stackdepth integer_mod exec_do*times () boolean_frominteger exec_shove (exec_rot ("Fizz" 14) boolean_stackdepth (boolean_frominteger) boolean_yankdup "Fizz" "Buzz") integer_eq integer_yankdup "Fizz" exec_do*while ("Buzz" exec_when ((string_concat integer_inc exec_do*times string_replacefirst))))`

**Program Size**: 44

### Results (4 - "fizzbuzz_3_4.txt"):

**Status**: Failed.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `(in1 integer_lt in1 integer_gte exec_stackdepth in1 exec_yank exec_yankdup integer_dec in1 exec_stackdepth boolean_dup integer_mod integer_fromstring exec_pop () in1 exec_stackdepth string_emptystring integer_mod integer_rot exec_yank integer_shove string_length integer_mult string_yank exec_do*count ("Fizz" integer_stackdepth) "Buzz" string_concat exec_yankdup in1 integer_dup boolean_frominteger string_frominteger string_stackdepth boolean_yankdup)`

**Program Size**: 42

**Errors**: [1 0 0 0 0 1 1 0 0 0 0 0 0 0 0 0 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 0]

**Total Errors**: 7

### Results (5 - "fizzbuzz_3_5.txt"):

**Status**: Failed.

**Generations**: 1001 (Max)

**Final Partially Simplified (Incorrect) Program**: `(exec_do*while (exec_do*while (string_split exec_do*while (integer_fromboolean integer_stackdepth in1 string_flush string_frominteger string_eq in1 integer_dup exec_yankdup) integer_lte "Buzz" exec_yankdup integer_add integer_mod integer_add boolean_dup integer_mod "Fizz" boolean_empty integer_eq "Buzz" boolean_frominteger string_concat exec_do*count (exec_dup (string_split) integer_gt boolean_not) in1 integer_sub exec_empty string_contains integer_yank "Buzz" integer_mod exec_do*range (integer_mod "Fizz" integer_fromboolean boolean_shove exec_do*count (string_shove)))))`

**Program Size**: 54

**Errors**: [0 0 0 0 0 0 1 0 0 0 0 1 0 1 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0]

**Total Errors**: 5

*********************************************************************************************************

<a name="fourth"/>
## Final Thoughts:

Clojush successfully generated a program for all three of our setups. For the last setup, it even managed to generate a solution using less information than a person would have. Thus, we would say Clojush could pass this interview question (given enough tries!).



********************************************************************
Research/Project done by: Maggie Casale, Mark Lehet, Jacob Opdahl