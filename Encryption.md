![](http://i.imgur.com/M1tYFaz.png?1)

You might have heard of Caesar's cipher, one of the simplest and oldest encryption methods. In this cipher, every letter is replaced by another letter that is a fixed number of positions away in the alphabet. For example, for a shift of `5`, `A` gets replaced by `F`, `h` gets replaced by `m`, et cetera. Characters other than letters – for example, spaces and punctuation marks – do not get replaced. Make sure to preserve the capitalization of the characters.

For this mini project, we would like you to write a program that takes to inputs: the shift (an integer), and an encrypted text (a string). As output, the program should give the decrypted version of the text (a string).

# Example
Input:
```
6
Ck grr robk ot g hahhrk ot znk ykg!
```

Output:
```
We all live in a bubble in the sea!
'''