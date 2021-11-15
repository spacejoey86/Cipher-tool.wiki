## Length
Shows the length of the text

## Playfair
Checks for pairs of letters (If they are found it cannot be a playfair cipher)

Note: It checks pairs that are 'alligned', so `abbc` doesn't contain doubles but `abccd` does
## Frequency analysis
Lists the frequency of each letter found in the ciphertext in order of descending frequency. Typically used after removing punctuation and spaces.

## Bigram frequencies

Lists the frequency of each pair of letters found in the ciphertext in order of decreasing frequency. Typically used after removing punctuation and spaces.

## Index of Coincedence

The chance of two randomly chosen letters in the text being the same. English plaintext, monoalphabetic and transposition ciphers will have an IoC of around 0.0667. For others such as polyalphabetic ciphers the expected value is around 0.0385 (Shorter keywords are expected to have a higher value)

## Word finder
Used for a monoalphabetic substitution cipher when you know a word that might be in the plaintext. Enter it in the box, and it will list potential matches in the ciphertext, based on where there are repeated letters. (Therefore it is only useful if you word has repeated letters in it; `cipher` is bad, `vigenere` and `substitution` are good. The longer the better). You can then use frequency analysis, bigrams etc. to see which is most likely, and then use the _substituition solver_ stage.

## Vigenere keyword length
Also known as periodic index of coincedence

For the potential keyword length two, it takes every second letter, finds the index of coincidence (IoC) for them. Takes the letters after every second letter and finds the IoC for them. Takes the average of these two numbers and displays it.

Repeats for potential keyword lengths up to the number entered in the box at the top.
For a vigenere cipher, you expect to see a spike (higher IoC) at the keyword length, and also at integer multiples of it. You can then use the  _partial vigenere_ stage to finish decoding it