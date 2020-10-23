# Encrypted Integer class family
A group of classes for storing an integer while efficiently keeping it encrypted in the memory.
In the memory it is saved as a floating-point number that is affected by random values. { encryptionKey1 & encryptionKey2 }
You can also reset the key's value with a method.

[TUTORIAL](https://github.com/JosepeDev/SimpleEncryptionTools/wiki/Examples-&-Tutorial)

# All the Encrypted Integer classes have:

Properties:
* Value - Returns the decrypted value of the stored int. It'll work exactly as an int.

Methods:
* ResetEncryptionKeys() - Changes the random values that effect the stored int while keeping its value
* ToString() - Returns the value of the stored int as a string.

# Types of Encrypted Integer classes

* EncryptedInt - The classic EncryptedInt class. Simple and most recommended.

* EncryptedInteger<> - A generic EncryptedInt class that can store all type of integers (sbyte, short, int, long)

* EncryptedInt08 - A class inherited from the generic EncryptedInteger class, ready for storing an 8-bit integer (sbyte).
* EncryptedInt16 - A class inherited from the generic EncryptedInteger class, ready for storing a 16-bit integer (short).
* EncryptedInt32 - A class inherited from the generic EncryptedInteger class, ready for storing a 32-bit integer (int).
* EncryptedInt64 - A class inherited from the generic EncryptedInteger class, ready for storing a 64-bit integer (long).
