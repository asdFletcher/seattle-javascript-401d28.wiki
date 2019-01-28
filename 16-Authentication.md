# 16 Authentication

### Storing passwords

**There are various ways to store passwords.**

Bad ways:
- Plain text
   - bad because it is insecure
- md5 or sha1 hash
   - in theory, this is a 1-way hash, but in reality it is not
- sha1( salt + password)
  - better, but ultimately still crackable with enough CPU power
- sha1( unique salt + password)
  - still better, but just increases the time to guess the right password

Decent ways:
-  sha256
  - no known vulnuerabilities
  - ultimately, can be guessed though...

Good ways:
- bcrypt, or PBKDF2
  - designed to be slow, at 100ms per iteration, to make it less feasible to guess the password. About 10,000 times slower than sha1


### Authentication

- basic authentication

Basic authentication simply sends the password and user name via HTTP request to the server in order to authenticate the user. 

Basic authentication provides no security for the password in-transit, it is merely encoded (not encrypted). So HTTPS must be used with basic authentication. 

- JWT (JSON web tokens), Authorization Bearer <token>

JWTs are not encriypted (but they can be). The security comes from being signed - verifying the integrity of the data sent. When a user is signed in, they have a token, which can be made 1-time-use and used to verify that they are really the logged-in-user.

Provides the ability to securely send data between parties.

### General security:
- passwords should have a minimum complexity
  - length
  - characters
  - prevent common words
- passwords should be securely recoverable
- require re-auth for sensitive features
- consider 2FA 
- monitor brute force attacks
- consider OAuth

