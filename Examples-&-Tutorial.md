## Setup
Make sure you have these classes:
* EncryptionTools - Not a class you should use. But it is a requirement to have it if you want to use the Encrypted Integers.

Lets say you want to create variable for a score inside a video game.
With a simple program like CheatEngine and many more, anyone can edit the value of this variable.
This is when you want to use an EncryptedInteger.

## Which type to use?

* EncInt - The EncryptedInteger struct. Every time you change it's value, the random numbers that effect it's value change too.
* EncLong - The same thing as the class above, but for a 64-bit integer (a long).
* EncryptedInt - The EncryptedInteger class. The random numbers that effect the saved value need to be changed manually.

## EncInt/EncLong Structure example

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
* Example of EncInt (Encrypted Int):
```csharp
// Creating
EncInt score;

// Creating and assigning
EncInt score = 6;

// Assigning
score = 13;

// Changing
score += 1;
```
## Encrypted Int class examples:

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