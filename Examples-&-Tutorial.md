## Encrypted Int class

Lets say you want to create variable for a score inside a video game.
With a simple program like CheatEngine and many more, anyone can edit the value of this variable.
This is when you want to use the EncryptedInt class. Make sure you also import the "EncryptionTools" class.
* Example of normal int
```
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
```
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
```
score.ResetEncryptionKeys();
```
* It is less efficient, but you can also do the same thing by assignig the the EncryptedInt you have to a new one with the same stored value,
because everytime an enrypted int is created, a new encryption keys are generated.
```
score = new EncryptedInt(score.Value);
```