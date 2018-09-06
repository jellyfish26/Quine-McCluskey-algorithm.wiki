Welcome to the Quine-McCluskey-algorithm wiki!

# First
Generate truth table from logical expression.  
Example：\~D\~CBA + \~D\~CB\~A + \~DC\~B\~A + \~DC\~BA + D\~CBA + D\~CB\~A

| input |   |   |   | output | number |
|:-----:|:-:|:-:|:-:|:------:|:------:|
|   D   | C | B | A |        |        |
|   0   | 0 | 1 | 0 |    1   |    2   |
|   0   | 0 | 1 | 1 |    1   |    3   |
|   0   | 1 | 0 | 0 |    1   |    4   |
|   0   | 1 | 0 | 1 |    1   |    5   |
|   1   | 0 | 1 | 0 |    1   |   10   |
|   1   | 0 | 1 | 1 |    1   |   11   |

# Second 
The truth table is classified by the number of 1.
  
| input |   |   |   | output |    label    | minimum | number |
|:-----:|:-:|:-:|:-:|:------:|:-----------:|:-------:|:------:|
|   D   | C | B | A |        | number of 1 |         |        |
|   0   | 0 | 1 | 0 |    1   |      1      |  false  |    2   |
|   0   | 1 | 0 | 0 |    1   |      1      |  false  |    4   |
|   0   | 0 | 1 | 1 |    1   |      2      |  false  |    3   |
|   0   | 1 | 0 | 1 |    1   |      2      |  false  |    5   |
|   1   | 0 | 1 | 0 |    1   |      2      |  false  |   10   |
|   1   | 0 | 1 | 1 |    1   |      3      |  false  |   11   |

# Third (Roop)
Compare minimal terms together.  

| input |   |   |   | output |    label    | minimum | number |
|:-----:|:-:|:-:|:-:|:------:|:-----------:|:-------:|:------:|
|   D   | C | B | A |        | number of 1 |         |        |
|   0   | 0 | 1 | - |    1   |      1      |  false  |   2,3  |
|   -   | 0 | 1 | 0 |    1   |      1      |  false  |   2,10 |
|   0   | 1 | 0 | - |    1   |      1      |  true   |   4,5  |
|   -   | 0 | 1 | 1 |    1   |      2      |  false  |   3,11 |
|   1   | 0 | 1 | - |    1   |      2      |  false  |  10,11 |

Next  

| input |   |   |   | output |    label    | minimum |   number  |
|:-----:|:-:|:-:|:-:|:------:|:-----------:|:-------:|:---------:|
|   D   | C | B | A |        | number of 1 |         |           |
|   -   | 0 | 1 | - |    1   |      1      |  true   | 2,3,10,11 |

# Forth
Require　mandatory term.

|      | 2 | 3 | 4 | 5 | 10 | 11 | Required |
|:----:|:-:|:-:|:-:|:-:|:--:|:--:|:--------:|
| 010- |   |   | x | x |    |    |   true   |
| -01- | x | x |   |   |  x |  x |   true   |

There may be cases where there are selection terms, but selection terms are calculated using different functions.

## Estimated calculation amount
O(3^N)