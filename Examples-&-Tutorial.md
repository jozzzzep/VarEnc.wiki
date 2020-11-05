## Setup
Make sure you have these classes:
* EncryptionTools - Not a class you should use. But it is a requirement to have it if you want to use the Encrypted Integers.
* EncryptedIntegers - Some classes depend on it.

## eint/elong Structure

Lets say you want to create variable for a score inside a video game.
With a simple program like CheatEngine and many more, anyone can edit the value of this variable.
This is when you want to use the "eint" struct. Make sure you also import the "EncryptionTools" class.
You also have another variation of this struct called "elong", it's the same thing but for storing a 64-bit integer.

* Example of normal int
```csharp
// Creating
int score;

// Creating and assigning
int score = 6;

// Assigning
score = 13;

// Changing
score += 1;
```
* Example of eint (Encrypted Int):
```csharp
// Creating
eint score;

// Creating and assigning
eint score = 6;

// Assigning
score = 13;

// Changing
score += 1;
```

## If you want to use it as a class, which class to use?
These are all the Encrypted Integer classes:
* EncryptedInt - The classic EncryptedInt class. Simple and most recommended.

* EncryptedInteger<> - A generic EncryptedInt class that can store all type of integers (sbyte, short, int, long)

* EncryptedInt08 - A class inherited from the generic EncryptedInteger class, ready for storing an 8-bit integer (sbyte).
* EncryptedInt16 - A class inherited from the generic EncryptedInteger class, ready for storing a 16-bit integer (short).
* EncryptedInt32 - A class inherited from the generic EncryptedInteger class, ready for storing a 32-bit integer (int).
* EncryptedInt64 - A class inherited from the generic EncryptedInteger class, ready for storing a 64-bit integer (long).

## Encrypted Int class

Lets say you want to create variable for a score inside a video game.
With a simple program like CheatEngine and many more, anyone can edit the value of this variable.
This is when you want to use the EncryptedInt class. Make sure you also import the "EncryptionTools" class.
* Example of normal int
```csharp
// Creating
int score;

// Creating and assigning
int score = 6;

// Assigning
score = 13;

// Changing
score += 1;
```
* Example of encrypted int:
```csharp
// Creating:
EncryptedInt score = new EncryptedInt();

// Creating and assigning
EncryptedInt score = new EncryptedInt(6);

// Assigning
score.Value = 13;

// Changing
score.Value += 1;
```
* With the "Value" Property of the EncryptedInt class, you can edit and get the decrypted value of the int. ^
* Another thing you can do, is to change the encryption keys that effect the encrypted value of your int.
You can do it by simply using the method ResetEncryptionKeys(). It'll change the keys but will keep the stored int.
```csharp
score.ResetEncryptionKeys();
```
* It is less efficient, but you can also do the same thing by assignig the the EncryptedInt you have to a new one with the same stored value,
because everytime an enrypted int is created, a new encryption keys are generated.
```csharp
score = new EncryptedInt(score.Value);
```