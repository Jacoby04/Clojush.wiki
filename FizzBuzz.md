# Fizzbuzz Problem

This problem typically involves going through an array of integers and printing the integers. However, we will only work with a single integer input to simplify the problem. If the integer is divisible by 3, print “Fizz” instead. If divisible by 5, print “Buzz” instead. If divisible by 3 and 5, print “FizzBuzz” instead. If not divisible by any of those, print "x" where x is the integer.

## Initial Setup (1)

Without understanding a whole lot about what is happening under the hood with Clojush, we got the Fizzbuzz problem set up such that we could start trying to generate programs to solve the problem.

### Inputs (Test Cases):
* [3]
* [6]
* [9]
* [12]
* [5]
* [10]
* [15]
* [18]
* [21]
* [24]
* [27]
* [20]
* [25]
* [30]
* [99]
* [69]
* [125]
* [100]
* [150]
* [225]
* [210]
* [1]
* [2]
* [4]
* [7]
* [11]
* [13]
* [14]
* [16]
* [17]
* [22]
* [28]
* [29]
* [101]
* [1007]
* [511]
* [613]
* [704]
* [89]
* [91]
* [707]
* [623]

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

**Simplified Program**: (5 16 string_emptystring in1 string_yankdup 15 string_stackdepth in1 "Fizz" integer_swap 16 15 string_stackdepth in1 "Fizz" integer_rot boolean_rot integer_mod boolean_yankdup string_eq string_eq exec_yank string_replacefirst exec_do*range ("Buzz" string_replacefirst "Fizz") "FizzBuzz" integer_eq 15 string_yank integer_fromboolean 3 integer_dec exec_while boolean_stackdepth 16 string_stackdepth integer_rot in1 exec_while boolean_frominteger string_frominteger)

**Program Size**: 45

### Results (2 - "fizzbuzz_1_2.txt"):

**Status**:

**Generations**:

**Simplified Program**:

**Program Size**:

### Results (3 - "fizzbuzz_1_3.txt"):

**Status**:

**Generations**:

**Simplified Program**:

**Program Size**:

### Results (4 - "fizzbuzz_1_4.txt"):

**Status**:

**Generations**:

**Simplified Program**:

**Program Size**:

### Results (5 - "fizzbuzz_1_5.txt"):

**Status**:

**Generations**:

**Simplified Program**:

**Program Size**:




