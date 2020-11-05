A group of classes and structures for storing an integer while efficiently keeping it encrypted in the memory.
In the memory it is saved as a floating-point number that is affected by random values. { encryptionKey1 & encryptionKey2 }
If you're using the class version, you need to manually reset the key's value with a method.
The structure version resets their values everytime you change the int's values.

Lets say you want to create variable for a score inside a video game.
With a simple program like CheatEngine and many more, anyone can edit the value of this variable.
This is when you want to use an EncryptedInteger.

## Which type to use?

* EncInt - The EncryptedInteger struct. Every time you change it's value, the random numbers that effect it's value change too.
* EncLong - The same thing as the class above, but for a 64-bit integer (a long).
* EncryptedInt - The EncryptedInteger class. The random numbers that effect the saved value need to be changed manually.


[TUTORIAL](https://github.com/JosepeDev/SimpleEncryptionTools/wiki/Examples-&-Tutorial)