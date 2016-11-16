![](http://i.imgur.com/AxvuGVy.png?1)

A Fibonacci series is defined as: "a series of numbers in which each number (Fibonacci number) is the sum of the two preceding numbers". You probably know the simplest version, which has the seed values – the first two numbers of the series, at index `0` and `1` – `1` and `1`. This results in the series `1, 1, 2, 3, 5, 8, 13, ...`

The program that we would like you to make for this mini project, should work with all Fibonacci series. It will receive two lines of input, which contain the seed values (integers).

Next, the program will receive six more lines of input (integers). These integers are three pairs. For each of the pairs, the program should do the following:

* For the first item, it should check whether the number is in the Fibonacci series. If this is the case, output the index  of that number. If it's not the case, output the Fibonacci number (so not the index) that comes closest.
* For the second item, it should output the Fibonacci number at that index.

**Important**: the indexes start at `0`.

# Example
Input:
```
1
2
75
9
3
5
102
42
```

*`1` and `2` define the series: `1, 2, 3, 5, 8, 13, 21, 34, 55, 89, ...`*

*The first pair: `75` and `9`.*

*Since `75` is not in the series, find the closest number.*

Output:
```
89
```

*Find the number at index `9`.*

Output:
```
89
```

*The second pair: `3` and `5`.*

*Since `3` is in the series, find the index.*

Output:
```
2
```

*The other outputs can be found in the same way.*