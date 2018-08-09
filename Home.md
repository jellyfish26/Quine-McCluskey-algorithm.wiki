Welcome to the Quine-McCluskey-algorithm wiki!

# First
Generate truth table from logical expression.  
Example：\~D\~CBA + \~D\~CB\~A + \~DC\~B\~A + \~DC\~BA + DCBA + DCB\~A

| input |   |   |   | output | label  |
|:-----:|:-:|:-:|:-:|:------:|:------:|
|   D   | C | B | A |        |        |
|   0   | 0 | 0 | 0 |    0   |    0   |
|   0   | 0 | 0 | 1 |    0   |    1   |
|   0   | 0 | 1 | 0 |    1   |    2   |
|   0   | 0 | 1 | 1 |    1   |    3   |
|   0   | 1 | 0 | 0 |    1   |    4   |
|   0   | 1 | 0 | 1 |    1   |    5   |
|   0   | 1 | 1 | 0 |    0   |    6   |
|   0   | 1 | 1 | 1 |    0   |    7   |
|   1   | 0 | 0 | 0 |    0   |    8   |
|   1   | 0 | 0 | 1 |    0   |    9   |
|   1   | 0 | 1 | 0 |    0   |   10   |
|   1   | 0 | 1 | 1 |    0   |   11   |
|   1   | 1 | 0 | 0 |    0   |   12   |
|   1   | 1 | 0 | 1 |    0   |   13   |
|   1   | 1 | 1 | 0 |    1   |   14   |
|   1   | 1 | 1 | 1 |    1   |   15   |

# Second 
The truth table is classified by the number of 1.
