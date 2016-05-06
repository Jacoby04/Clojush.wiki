# Primality Problem

[Initial Setup](#first) <br>
[More Test Cases Setup (100)](#second) <br>
[Even More Test Cases Setup (200)](#third) <br>
[Integer Return](#fourth)

This problem involves checking to see whether an integer is prime. In practice, we often do this by first checking to see if an integer is even, and then checking the odds by: integer modulo incrementing odd integers. If prime, the integer should have a remainder if divided by any lower integer. 

A good source for prime numbers: http://compoasso.free.fr/primelistweb/page/prime/liste_online_en.php

Another good source for RANDOM primes, or the 'nth' prime: https://primes.utm.edu/nthprime/index.php

****************************************************************************************************

<a name="first"/>
## Initial Setup

Not knowing exactly what would happen with primality, we modified the test cases and only gave it a random generator.

### Inputs (Test Cases):

| Type | Data |
|---|---|
| Primes | 1, 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67 |
|Not Primes | 4, 6, 8, 9, 10, 12, 14, 15, 16, 18, 20, 21, 22, 24, 25, 26, 27, 28, 10000000, 69 |

### Error Function:

The error function we started with is simple. It returns an error of 1 if the actual value differs from the expected value, and it returns an error of 0 if they are the same.

### Stacks Included:

* integer
* boolean
* exec

### Other Pieces Included:

Constants: Random generator between 0 and 100 

### Results (General):

After the initial attempt, all of our ten runs "succeeded". However, we found that some solutions were not solutions at all and that our test cases were memorized rather. Other solutions only worked because Clojush only runs a certain number of instructions for each generated program before finishing, but the generated programs would fail if given time to finish. After inspecting all the programs that "succeeded" for the first setup, it turned out that none truly solved the problem. They either fail for numbers outside the test cases, failed if given enough time to run all instructions, fail due to going into infinite loops, or some combination of these.

****************************************************************************************************

<a name="second"/>
## More Test Cases Setup (100)

We are going to try exploring utilizing more test cases for the second attempt (such as very high integers, non-sequential numbers). We are going to do this because we believe the first setup was leading to some learning about prime numbers. Since all the results for the first setup runs completed in relatively short numbers of generations, it should be able to handle more test cases, which might provide enough knowledge to successfully evolve a solution to the primality problem.

### Inputs (Test Cases):

| Type | Data |
|---|---|
| Primes    | 1, 2, 3, 5, 7,  11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 2011, 2749, 3041, 3769, 4463, 4513, 405239, 407207, 774523, 809929, 973129, 977609, 1059467, 1240013, 1289803, 1299791, 1299827, 101663, 865061, 873157 |
|Not Primes | 4, 6, 8, 9, 10, 12, 14, 15, 16, 18, 20, 21, 22, 24, 25, 26, 27, 28, 30, 32, 33, 34, 35, 36, 38, 39, 40, 42, 44, 45, 2012, 2748, 3040, 3770, 4462, 4514, 405238, 407206, 774524, 809920, 973124, 977602, 1059468, 1240010, 1289802, 1299794, 1299826, 101667, 865068, 873150 |

### Error Function:

Same as previous setup.

### Stacks Included:

Same as previous setup.

### Other Pieces Included:

Same as previous setup.

### Results (General):

This time, we had 5 out of our ten runs tell us that they were "successful". Unfortunately, like last time, all of them are not truly working. However, some of them did get much closer to working primality tests. The main improvement we saw was some of the solutions generating program that relied more heavily on integer operations and less heavily on exec operations; in general, these tended to give correct results for more values, and these programs all were able to end in an appropriate number of steps. The biggest issue encountered with these programs was that they weren't able to realize that odd, composite numbers were not prime. Upon further reflection, this might be because almost all of our test composite numbers were even. Thus, we would like to give this one more go when throwing *even more* test cases at Clojush. For reference, we will put, what we believe was, the program that seemed to work the best.

### Results (1 - "primality_2_1.txt"):

**Status**: "Success"... not.

**Generations**: 156

**Simplified Program**: `(in1 integer_dec integer_dec integer_dec boolean_empty exec_yankdup integer_dec integer_dec in1 integer_dec integer_dec integer_dec integer_dec boolean_empty exec_yankdup integer_dec in1 integer_dec integer_dec in1 integer_dec integer_dec boolean_empty in1 integer_dec in1 integer_add in1 in1 integer_dup integer_dec in1 integer_mult boolean_empty boolean_and boolean_dup exec_yank boolean_and in1 boolean_eq exec_stackdepth integer_yank exec_stackdepth integer_mod boolean_rot integer_dec integer_mod exec_stackdepth integer_gte boolean_yank)`

**Program Size**: 51

****************************************************************************************************

<a name="third"/>
## Even More Test Cases Setup (200)

We are going to try exploring utilizing EVEN MORE test cases for the third attempt. Now we transition from using 100 test cases to 200, with half of these being prime numbers and the other half not. This time, we want to make sure we have enough odd composite numbers such that Clojush can better learn to distinguish between odd composite numbers ans prime numbers.

### Inputs (Test Cases):

| Type | Data |
|---|---|
| Primes    | 1, 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127, 131, 137, 139, 149, 151, 157, 163, 167, 173, 179, 181, 191, 193, 197, 199, 211, 223, 227, 2011, 2749, 3041, 3769, 4463, 4513, 405239, 407207, 774523, 809929, 973129, 977609, 1059467, 1240013, 1289803, 1299791, 1299827, 101663, 865061, 873157, 6907, 101359, 102203, 103237, 110563, 109507, 117679, 117751, 119503, 119417, 123493, 12112319, 12114643, 171102427, 171103267, 171112751, 1711100539, 1711104151, 1711102177, 17110979363, 17110985467, 17110994561, 17111009999, 15111006583, 15111009653, 15111013849, 35111012231, 35111011079, 35111012357, 35111003797 |
|Not Primes | 4, 6, 8, 9, 10, 12, 14, 15, 16, 18, 20, 21, 22, 24, 25, 26, 27, 28, 30, 32, 33, 34, 35, 36, 38, 39, 40, 42, 44, 45, 46, 48, 49, 50, 51, 52, 54, 55, 56, 58, 60, 62, 63, 64, 65, 66, 68, 69, 70, 72, 2012, 2748, 3040, 3770, 4462, 4514, 405238, 407206, 774524, 809920, 973124, 977602, 1059468, 1240010, 1289802, 1299794, 1299826, 101667, 865068, 873150, 121, 169, 289, 361, 841, 10000, 555, 1075, 123, 225, 961, 99995, 1369, 1405, 1681, 6969, 3333, 2209, 7895, 4445, 8885, 4489, 1675, 10201, 10335365569, 4044121, 8645, 71365, 749831642895, 713684295 |

### Error Function:

Same as previous setup.

### Stacks Included:

Same as previous setup.

### Other Pieces Included:

Same as previous setup.

### Results (General):

Basically, this didn't get us any closer. We ran 15 attempts that all were killed before completion. First, the large number of test cases caused this to take an extraordinarily large amount of time to run. Unfortunately for us, because of this, our runs were cut short (we're working in a CS lab, so others must've restarted the computer). Regardless, we don't think these runs were going to yield successful programs. All the runs got to around 500+ generations. Either the attempts still had a large number of errors and weren't close (50+ of 200 wrong), or the attempts had around 10-20 errors. For the ones with few errors, the programs had structures resembling failed attempts from previous setups. That is, they used a lot of exec functions that would almost certainly cause the program to run indefinitely; additionally, after viewing how many generations they had been present in the best programs for, we conclude they likely would not have been evolved out before the end to yield successful programs. As next steps, if people wanted to keep trying more test cases, a faster machine devoid of other users that will shut it down would be good. Alternatively, we think that increasing the ratio of integer functions to exec functions might help get rid of the issue of having so many attempts rely on these.

In reality, without letting the runs finish, these results are largely speculation and should be taken with a grain of salt. These should be run additional times, but due to the scope of the course we are investigating this for and the lack of hints toward promising results, we end our attempts here.

****************************************************************************************************

<a name="fourth"/>
## Integer Return

After playing with incrementing the amount of test cases, we're starting to see how difficult it is for primality to be evolved from simply a boolean. Now we'd rather transition into a different return type, namely, the number of factors a given integer has. Meaning, if the integer is prime, this will return 2, for the input integer and 1. For any non-prime integer, this number will be larger than 2. Minimum Ex) 4 has factors: 1, 2, and 4; while 3 has factors: 1 & 3. Another important aspect we're adding is limiting the given integer value to 1,000,000 and under. This is because it takes a good amount of time to find all factors of very large integers, and we're not trying to be excessive.

### Inputs (Test Cases):

| Type | Data |
|---|---|
| Prime | 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127, 131, 137, 139, 149, 151, 157, 163, 167, 173, 179, 181, 191, 193, 197, 199, 211, 223, 227, 2011, 2749, 3041, 3769, 4463, 4513, 405239, 407207, 774523, 809929, 973129, 977609, 992219, 994913, 996637, 997123, 997153, 101663, 865061, 873157, 6907, 101359, 102203, 103237, 110563, 109507, 117679, 117751, 119503, 119417, 123493, 984959, 983317, 986257, 462421, 461917, 467633, 13001, 12203, 14771, 17291, 21001, 25013, 27127, 29389, 15737, 16603, 44963, 16187, 16903 |
| Not Prime | 4, 6, 8, 9, 10, 12, 14, 15, 16, 18, 20, 21, 22, 24, 25, 26, 27, 28, 30, 32, 33, 34, 35, 36, 38, 39, 40, 42, 44, 45, 46, 48, 49, 50, 51, 52, 54, 55, 56, 58, 60, 62, 63, 64, 65, 66, 68, 69, 70, 72, 2012, 2748, 3040, 3770, 4462, 4514, 405238, 407206, 774524, 809920, 973124, 977602, 109468, 140010, 189802, 299794, 129826, 101667, 865068, 873150, 121, 169, 289, 361, 841, 10000, 555, 1075, 123, 225, 961, 99995, 1369, 1405, 1681, 6969, 3333, 2209, 7895, 4445, 8885, 4489, 1675, 10201, 103335, 404120, 8645, 71365, 749834, 1000000 |

### Error Function:

Same as previous setup.

### Stacks Included:

Same as previous setup.

### Other Pieces Included:

Same as previous setup.

### Results (General):

Unfortunately, our runs for this setup are experiencing the same issues as our runs for the previous setup. Each attempt is taking a LONG time to run on the machines we have available in the lab. Fortunately, no one has killed the processes yet. With that said, after about 5 days of running, each attempt is only at about generation 150 (with a max of 1001). Additionally, none of them have made notable progress toward solving the problem. Of the 200 test cases, all of the setups have an error of at least 80 still. What is interesting is each attempt seemed to start off their runs in the same manner. That is, they had the test cases for almost all the prime numbers correct (returned 2 for the 2 factors), but they failed almost all the composite numbers. Thus, we see close to the 50% error rate; some of the composites have evolved to be correct over time, with no notable pattern to how this is occurring. At this rate, assuming the processes aren't stopped in their tracks, these will take more time to complete than we have time remaining in the semester. 

Based on early results, we don't believe that this is going to be any more successful than regular primality. It has shown less progress early on than "successful" primality attempts did. In other words, we do not believe any of the attempts would yield successful programs given the time needed to complete their runs. However, as with before, this thought is largely speculation and should be taken with a grain of salt. If anyone would like to run these and see where they get, our last modifications to the primality problem left it in the exact state we used to run this setup, so if someone has the time and the processing resources, feel free to test our conjectures! For anyone wishing to continue on digging into this problem, we would recommend using less test cases for the next setup. In hindsight, we believe we should've went back to 100 test cases when switching to the new version of primality that checks for primes using a list of factors. It might be useful to start with a lower upper bound as well (say 1,000 or 10,000 rather than 1,000,000) to ensure that something promising can occur in the first place before scaling up. One last theory we have is that it might be useful to include composite numbers with a wider range of factors for test cases.




********************************************************************
Research/Project done by: Maggie Casale, Mark Lehet, Jacob Opdahl