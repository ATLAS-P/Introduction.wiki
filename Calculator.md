![](http://i.imgur.com/TSwQUgF.png?1)

For this mini project, we would like you to make an actual calculator! As input, your program will receive a string of numbers and operators. The program should output the result after calculating the input and then exit itself.

Important to know:
* All numbers in the input will be natural and between `0` and `9` (both included).
* Your program should support the operations `+` (addition), `/` (division), `-` (subtraction), `*` (multiplication), `^` (exponentiation)
* Your program should support the proper use of brackets `(` and `)`.
* The order of operation in the input will always be unambiguous: as long as you calculate the brackets in the right order, the order in which the other operations are calculated by your program should not matter.
  * For example, `1-2-3` will never be given as input, since it could be read as `(1-2)-3=-4` or `1-(2-3)=2`.
* The input won't contain double operators (like `--`), and won't contain negative numbers.
* The output should be as exact as possible

# Example
Input:
```
9+(8*(4/2))+(2^7)
```

Output:
```
153
```