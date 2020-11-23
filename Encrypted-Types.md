### Encrypted Types
![img](https://i.imgur.com/rIKRq3i.png)

**A group of classes and structures for storing values while efficiently keeping it encrypted in the memory.**  
**In memory, they are saved as a "weird" value that is affected by random values (encryption keys).**  
**You can find all the EncTypes in [this](https://github.com/JosepeDev/Variable-Encryption/tree/main/EncTypes) folder. You can also use the** 
**[benchmark](https://github.com/JosepeDev/Variable-Encryption/wiki/VarEnc's-Benchmark) executable file, to speed test each type.**  

Let's say you want to create a variable for a score inside a video game.  
With a simple program like CheatEngine and many more, anyone can edit the value of this variable.  
This is when you want to use an EncType. Each type does not depend on the other.  

## Which type to use?

- EncInt - For storing an int. Every time you change its value, the random numbers that affect its value change too.
- EncLong - The same thing as the struct above, but for a 64-bit integer (a long).
- EncFloat - The same thing as the struct above, but for a Single (float).
- EncDouble - The same thing as the struct above, but for a Double.
- EncDecimal - The same thing as the struct above, but for a Decimal.
- EncString - An EncType class for a string type, that uses an XOR bitwise encryption.

You can find the EncTypes library [here](https://github.com/JosepeDev/Variable-Encryption/tree/main/EncTypes)

## Examples

#### Creating and assigning

```csharp
int normalInt = 11;
EncInt encryptedInt = 11;

// Works the same with these

double normalDouble = 8.109901;
EncDouble encryptedDouble = 8.109901;

// Works the same with these

string normalString = "That's a text";
EncString encryptedString = "That's a text";
```

**They will work the same as their normal type. Even with Incrementing/Decrementing/Multiplying/Dividing/Comparing.**  
**But in the background it is encrypted. Without you worrying about encryption or decryption, you work with your variables just the same.**  
**You can also combine and/or compare an EncType with its normal type and vice versa.**  