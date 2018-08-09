Welcome to the Quine-McCluskey-algorithm wiki!

# First
Generate truth table from logical expression.  
Example：\~D\~CBA + \~D\~CB\~A + \~DC\~B\~A + \~DC\~BA + DCBA + DCB\~A

| input |   |   |   | output | number |
|:-----:|:-:|:-:|:-:|:------:|:------:|
|   D   | C | B | A |        |        |
|   0   | 0 | 1 | 0 |    1   |    2   |
|   0   | 0 | 1 | 1 |    1   |    3   |
|   0   | 1 | 0 | 0 |    1   |    4   |
|   0   | 1 | 0 | 1 |    1   |    5   |
|   1   | 1 | 1 | 0 |    1   |   14   |
|   1   | 1 | 1 | 1 |    1   |   15   |

# Second 
The truth table is classified by the number of 1.
  
| input |   |   |   | output |    label    |
|:-----:|:-:|:-:|:-:|:------:|:-----------:|
|   D   | C | B | A |        | number of 1 |
|   0   | 0 | 1 | 0 |    1   |      1      |
|   0   | 1 | 0 | 0 |    1   |      1      |
|   0   | 0 | 1 | 1 |    1   |      2      |
|   0   | 1 | 0 | 1 |    1   |      2      |
|   1   | 1 | 1 | 0 |    1   |      3      |
|   1   | 1 | 1 | 1 |    1   |      4      |