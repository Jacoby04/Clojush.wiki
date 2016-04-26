# Primality Problem

[Initial Setup](#first) <br>
[With Integer Setup](#second) <br>
[With Character Setup](#third) <br>
[With Character Setup (Fixed)](#fourth)

This problem involves checking to see whether an integer is prime. In practice, we often do this by first checking to see if an integer is even, and then checking the odds by: integer modulo incrementing odd integers. If prime, the integer should have a remainder if divided by any lower integer. After the initial attempt, we found that some solutions were not solutions at all and memorized our test cases rather. We are going to try exploring varying amounts test cases this time around. First, we'll look at adding in more test cases (such as very high integers, or other ways of testing).

<a name="first"/>
## Initial Setup (1)

Not knowing exactly what would happen with primality, we modified the test cases and only gave it a random generator.

### Inputs (Test Cases):
* [1]
* [2]
* [3]
* [5]
* [7]
* [11]
* [13]
* [17]
* [19]
* [23]
* [29]
* [31]
* [37]
* [41]
* [43]
* [47]
* [53]
* [59]
* [61]
* [67]
* [4]
* [6]
* [8]
* [9]
* [10]
* [12]
* [14]
* [15]
* [16]
* [18]
* [20]
* [21]
* [22]
* [24]
* [25]
* [26]
* [27]
* [28]
* [10000000]
* [69]

### Error Function:

The error function we started with is simple. It returns an error of 1 if the actual value differs from the expected value, and it returns an error of 0 if they are the same.

### Stacks Included:

* integer
* boolean
* exec

### Other Pieces Included:

Constants: Random generator between 0 and 100 

### Results (1 - "primality_1_1.txt"):

**Status**: Success. <- Lies

**Generations**: 110

**Simplified Program**: (boolean_dup in1 exec_yankdup boolean_yankdup exec_while () boolean_stackdepth exec_stackdepth integer_mult exec_shove () exec_shove (boolean_dup in1 boolean_invert_second_then_and boolean_yankdup 64 integer_yankdup) integer_fromboolean boolean_stackdepth exec_empty exec_do\*range (integer_stackdepth boolean_stackdepth exec_do\*count boolean_yank integer_mod integer_mod integer_eq boolean_stackdepth) boolean_rot boolean_empty integer_lte exec_do*while () boolean_or exec_empty boolean_pop exec_empty boolean_pop exec_stackdepth boolean_not)

**Program Size**: 45
