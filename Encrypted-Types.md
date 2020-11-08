A group of classes and structures for storing values while efficiently keeping it encrypted in the memory. In the memory they are saved as a "weird" value that is affected by random values (encryptionKeys). You can find the all the EncTypes in this folder. You can also use the benchmark executable file, to speedtest each type.

Lets say you want to create variable for a score inside a video game.
With a simple program like CheatEngine and many more, anyone can edit the value of this variable.
This is when you want to use an EncType. Eech type does not depend on the other.

## Which type to use?

* EncInt - The EncryptedInteger struct. Every time you change it's value, the random numbers that effect it's value change too.
* EncLong - The same thing as the struct above, but for a 64-bit integer (a long).
* EncFloat - The same thing as the struct above, but for a Single (float).
* EncDouble - The same thing as the struct above, but for a Double.
* EncDecimal - The same thing as the struct above, but for a Decimal.
* EncString - An EncType class for a string type, that uses a XOR bitwise encryption.

[TUTORIAL](https://github.com/JosepeDev/SimpleEncryptionTools/wiki/Examples-&-Tutorial)