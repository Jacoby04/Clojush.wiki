# Primality Problem
| 1 | 2 | 3 | 3 |   |
|---|---|---|---|---|
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |
[Initial Setup](#first) <br>
[More Test Cases Setup](#second) 

This problem involves checking to see whether an integer is prime. In practice, we often do this by first checking to see if an integer is even, and then checking the odds by: integer modulo incrementing odd integers. If prime, the integer should have a remainder if divided by any lower integer. 

A good source for prime numbers: http://compoasso.free.fr/primelistweb/page/prime/liste_online_en.php

Another good source for RANDOM primes, or the 'nth' prime: https://primes.utm.edu/nthprime/index.php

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

### Results (General):

After the initial attempt, all of our ten runs "succeeded". However, we found that some solutions were not solutions at all and that our test cases were memorized rather. Other solutions only worked because Clojush only runs a certain number of instructions for each generated program before finishing, but the generated programs would fail if given time to finish. After inspecting all the programs that "succeeded" for the first setup, it turned out that none truly solved the problem. They either fail for numbers outside the test cases, failed if given enough time to run all instructions, fail due to going into infinite loops, or some combination of these.

### Results (1 - "primality_1_1.txt"):

**Status**: Success. <- Lies

**Generations**: 110

**Simplified Program**: (boolean_dup in1 exec_yankdup boolean_yankdup exec_while () boolean_stackdepth exec_stackdepth integer_mult exec_shove () exec_shove (boolean_dup in1 boolean_invert_second_then_and boolean_yankdup 64 integer_yankdup) integer_fromboolean boolean_stackdepth exec_empty exec_do\*range (integer_stackdepth boolean_stackdepth exec_do\*count boolean_yank integer_mod integer_mod integer_eq boolean_stackdepth) boolean_rot boolean_empty integer_lte exec_do*while () boolean_or exec_empty boolean_pop exec_empty boolean_pop exec_stackdepth boolean_not)

**Program Size**: 45



<a name="second"/>
## More Test Cases Setup (2)

We are going to try exploring utilizing more test cases for the second attempt (such as very high integers, non-sequential numbers). We are going to do this because we believe the first setup was leading to some learning about prime numbers. Since all the results for the first setup runs completed in relatively short numbers of generations, it should be able to handle more test cases, which might provide enough knowledge to successfully evolve a solution to the primality problem.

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
* [71]
* [73]
* [79]
* [83]
* [89]
* [97]
* [101]
* [103]
* [107]
* [109]
* [2011]
* [2749]
* [3041]
* [3769]
* [4463]
* [4513]
* [405239]
* [407207]
* [774523]
* [809929]
* [973129]
* [977609]
* [1059467]
* [1240013]
* [1289803]
* [1299791]
* [1299827]
* [101663]
* [865061]
* [873157]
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
* [30]
* [32]
* [33]
* [34]
* [35]
* [36]
* [38]
* [39]
* [40]
* [42]
* [44]
* [45]
* [2012]
* [2748]
* [3040]
* [3770]
* [4462]
* [4514]
* [405238]
* [407206]
* [774524]
* [809920]
* [973124]
* [977602]
* [1059468]
* [1240010]
* [1289802]
* [1299794]
* [1299826]
* [101667]
* [865068]
* [873150]

### Error Function:

Same as previous setup.

### Stacks Included:

Same as previous setup.

### Other Pieces Included:

Same as previous setup.

### Results (General):

<a name="third"/>
## More Test Cases Setup (3)

We are going to try exploring utilizing more test cases for the second attempt (such as very high integers, non-sequential numbers). Now we transition from using 100 test cases to 200, with half of these being prime numbers and the other half not.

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
* [71]
* [73]
* [79]
* [83]
* [89]
* [97]
* [101]
* [103]
* [107]
* [109]
* [113]
* [127]
* [131]
* [137]
* [139]
* [149]
* [151]
* [157]
* [163]
* [167]
* [173]
* [179]
* [181]
* [191]
* [193]
* [197]
* [199]
* [211]
* [223]
* [227]
* [2011]
* [2749]
* [3041]
* [3769]
* [4463]
* [4513]
* [405239]
* [407207]
* [774523]
* [809929]
* [973129]
* [977609]
* [1059467]
* [1240013]
* [1289803]
* [1299791]
* [1299827]
* [101663]
* [865061]
* [873157]
* [6907]
* [101359]
* [102203]
* [103237]
* [110563]
* [109507]
* [117679]
* [117751]
* [119503]
* [119417]
* [123493]
* [12112319]
* [12114643]
* [171102427]
* [171103267]
* [171112751]
* [1711100539]
* [1711104151]
* [1711102177]
* [17110979363]
* [17110985467]
* [17110994561]
* [17111009999]
* [15111006583]
* [15111009653]
* [15111013849]
* [35111012231]
* [35111011079]
* [35111012357]
* [35111003797]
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
* [30]
* [32]
* [33]
* [34]
* [35]
* [36]
* [38]
* [39]
* [40]
* [42]
* [44]
* [45]
* [46]
* [48]
* [49]
* [50]
* [51]
* [52]
* [54]
* [55]
* [56]
* [58]
* [60]
* [62]
* [63]
* [64]
* [65]
* [66]
* [68]
* [69]
* [70]
* [72]
* [2012]
* [2748]
* [3040]
* [3770]
* [4462]
* [4514]
* [405238]
* [407206]
* [774524]
* [809920]
* [973124]
* [977602]
* [1059468]
* [1240010]
* [1289802]
* [1299794]
* [1299826]
* [101667]
* [865068]
* [873150]
* [121]
* [169]
* [289]
* [361]
* [841]
* [10000]
* [555]
* [1075]
* [123]
* [225]
* [961]
* [99995]
* [1369]
* [1405]
* [1681]
* [6969]
* [3333]
* [2209]
* [7895]
* [4445]
* [8885]
* [4489]
* [1675]
* [10201]
* [10335365569]
* [4044121]
* [8645]
* [71365]
* [749831642895]
* [713684295]

### Error Function:

Same as previous setup.

### Stacks Included:

Same as previous setup.

### Other Pieces Included:

Same as previous setup.

### Results (General):