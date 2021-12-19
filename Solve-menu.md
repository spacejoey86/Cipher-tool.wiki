## Caesar shift
Choose encode or decode, and drag the slider/ press the up and down buttons to change the shift.
## Substitution
Enter a letter, and a letter to substitute it for.

They cannot be the same (no `A>A`), and you cannot substitute the same letter for multiple others (`A>b, A>c` is not allowed, but `A>b, C>b` is). These will make an error sound.

To undo a substitution, enter at least one of the letters and click un-substitute.
If you unsubstitute ` >b`, it will remove both `A>b` and  `C>b`

Tip: you can substitute a whole phrase at a time! Substituting `ABC>the` is equivalent to `A>t, B>h, C>e`.
This is especially useful with the word finder tool
## Affine
Choose encode or decode, and drag the sliders/ press the cycle button to change the shift.
## Vigenere
Enter the keyword and choose encode or decode.

See also the vigenere keyword length tool

## Rail fence
The first option describes how the cipher was encoded/how you want to encode it. The options are:

Write vertically read horizontally, with plaintext `plaintext`, ciphertext `pntlitxae` and keylength 3:

_This is the default and is by far the most common_
```
p       n       t
  l   i   t   x 
    a       e  
```
Write horizontally read vertically with the same plaintext and keylength, and ciphertext `pixnlttea`:
```
p       l       a
  i   n   t   e 
    x       t  
```
## Scytale

Similar to rail fence, the options now look like this:

Write vertically read horizontally, with plaintext `plaintext`, ciphertext `pielnxatt` and keylength 3:
```
p     i     e
  l     n     x
    a     t     t
```
Write horizontally read vertically with the same plaintext and keylength, and ciphertext `pielnxatt`:
```
p     l     a
  i     n     t
    e     x     t
```
## Morse
For decoding morse code. Your input should be dots (`.`) and dashes (`-`), seperated by spaces (` `)

Tip: use the substitution solver tool to get your input using the right characters if it isn't already. 