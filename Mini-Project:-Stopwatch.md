![](http://imgur.com/yYoY2DE.png)

Everyone needs a stopwatch every now and then. After finishing this mini project successfully, you'll be able to use your own from now on!

We would like you to write a program that measures the time that elapsed since the start of the program. The program should always be ready for input from the user, who has the following input options:
* `t` (shows the elapsed time in the format *1.230 s*)
* `p` (pauses the timer and shows the elapsed time, or resumes the timer)
* `l` (ends the lap and shows the lap time in the format *Lap x: 1.230 s*)
* `s` (shows the elapsed time and ends the program)

# Code
**Important note.** The program should only show (print) what is described in this description. Do not, for example, ask the user to give an input.

**Tip.** Look into Python's `time` module, and how to use it to find the current time in milliseconds.

**Tip.** Look into infinite `while` loops, to make sure the program always waits for input.

# Example
Input:
```
t
```

Output:
```
1.243 s
```

Input:
```
p
```

Output:
```
2.391 s
```

*The program pauses the timer.*

Input:
```
t
```

Output:
```
2.391 s
```

Input:
```
p
```

*The program resumes the timer.*

Input:
```
l
```

Output:
```
Lap 1: 12.950 s
```

Input:
```
l
```

Output:
```
Lap 2: 7.542 s
```

Input:
```
s
```

Output:
```
25.389 s
```

*The program ends itself.*