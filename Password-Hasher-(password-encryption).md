# PasswordHasher.cs
Static encryption class used to encrypt users' passwords based on PBKDF2 (Password Based Key Derivation Function 2).
## Design
### Properties
#### _SaltSize
- const int field set to 32, a.k.a. 256 bit-sized salt.
- salt can be described as a random generated string that is used in the hashing process, to make sure every created hash is unique.
#### _HashSize
- const int field set to 32, a.k.a 256 bit-sized hash.
- hash is the unique key to a unique password. Could be seen as the encrypted version of a password, meant for storing.
#### _Iterations
- const int of how many times the hashing process should iterate.
- set to 200k.

### Methods
#### Hash()
- Creates a unique hash with the SHA-256 algorithm.
- Returns a string formatted as "Iterations.Salt.Hash"

#### VerifyPassword()
- Attempts to verify whether inputted password is the password stored and hashed earlier through Hash().
- Takes the earlier formatted and stored string from Hash() and breaks out iteration, salt and hash in separate local variables.
- generates a new hash, this time with the inputted password.
- compares the stored hash with the newly generated hash.
- returns true if a match, false if not.