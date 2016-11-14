![](http://imgur.com/En0NHDF.png)

During the workshop, you have worked on a game in which you have to guess the game that the computer 'has in mind'.

For this mini project, we would like you to write the reversed version of this game. In this game, the user keeps a number between 1 and `N` (both included) in mind, which the computer has to guess. As a response to the computer's guesses, the user gives one of the following inputs:
* `l` (the number is lower than the guess)
* `h` (the number is higher than the guess)
* `c` (the computer guessed the number correctly)

Your program should use these responses to quickly find the number that the user has in mind. Once it has found the correct number, it should end itself.

# Code
**Important note.** The program should only show (print) what is described in this description. Do not, for example, ask the user to give an input.

Start your Python file with

```python
N = int(input())
```

to set `N`. The program should guess numbers between 1 and this `N`.

# Example
Input:
```
100
```

*The user has 44 in mind*.

Output:
```
59
```

Input:
```
l
```

Output:
```
38
```

Input:
```
h
```

Output:
```
44
```

Input:
```
c
```

*The program ends itself.*

Of course, the strategy that the computer uses in this example is not optimal.