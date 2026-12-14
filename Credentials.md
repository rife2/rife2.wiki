Authentication is very common in web applications and RIFE2 provides a solution
that is both flexible and easy to adopt.

The authentication features are split up into two main categories:
* managers that verify credentials and handle authentication sessions
* elements that protect sections of your site by relying on these managers

Either of these can be configured, tweaked and customized to make the
authentication features fit many custom scenarios.

Everything starts from the `Credentials` interface, which is essentially a
marker interface that merely extends the `Validated` interface, meaning that
credentials should be able to validate their own data elements using RIFE2's
[validation](Validation) features. A `CredentialsManager` is then able to
verify a particular type of credentials. It's expected that a concrete
credentials manager only works with a particular credentials class.

Credentials are what is verified to authorize access. They are typically checked
against stored user account information and submitted through an HTML form.

## RoleUser credentials

RIFE2 implements the common login and password credentials in the `RoleUser`
class. This optionally also supports a role so that certain sections of a
site can only be accessible to certain roles, and a flag that indicates whether
the authorization should be automatically remembered for auto-login.

The `MemoryUsers` and `DatabaseUsers` managers verify `RoleUser` credentials and
manage the stored user account information.

Let's take a look at how you could use `MemoryUsers` in an application:

```java
var users = new MemoryUsers()
    .addRole("admin")
    .addRole("editor")
    .addUser("testUser1", new RoleUserAttributes()
        .password("PBKDF2:600000:roZlScz9Pr5yssl1IeiGTg==:FRo1/be77KSeJqoLf6Cs/yNUyZG0Z6zCu+I1NyGr3c4=")) // testPassword1
    .addUser("testUser2", new RoleUserAttributes()
        .password("PBKDF2:600000:1x1WByoObjzPN2ir6nHZbA==:fPwHM4gzoDy+xsyEW65LAiMiPELWrpc9tFkzek5cH0E=")  // testPassword2
        .roles("admin", "editor"));
users.setPasswordEncryptor(StringEncryptor.PBKDF2);
```

This created a new `MemoryUsers` instance, adds the `admin` and `editor` roles,
and sets up two test users. The second user has those two roles, while the first
one doesn't.

## Password encryption

You'll also notice that the passwords have been encrypted but the clear text
versions have been added as comments for this example. Finally, a
`StringEncryptor` has been set to encrypt any clear passwords that are added
to the user manager.

Use PBKDF2 for passwords. It hashes each password with its own random salt and
600000 iterations, which makes a leaked table slow to crack, and it stores the
iteration count and the salt with the hash. A password stored with another
algorithm keeps working, since its prefix says how to check it.

When PBKDF2 is set as the encryptor, a login that doesn't exist still gets its
password hashed, so the time a refusal takes doesn't tell which logins exist.
That hash uses the default iterations, so passwords that were stored with
another count, like imported ones, still take a different time to check.
Without an encryptor, the password is hashed against a stored PBKDF2 password
instead. `MemoryUsers` takes the first one it can read, while `DatabaseUsers`
only uses one that has let somebody log in since it was created or its users
were removed, so set the encryptor.

> **NOTE:** the PBKDF2 encryptor is available as of RIFE2 v1.11.

RIFE2 knows that a string is already encrypted by checking if the prefix is one
of the supported string encryption algorithms. You can manually encrypt any
string by using the `rife.tools.StringEncryptor` on the command line.

For instance:

```
java -cp rife2-*.jar rife.tools.StringEncryptor PBKDF2:testPassword2
```

Results in a different hash every time, because of the salt, like:

```
PBKDF2:600000:1x1WByoObjzPN2ir6nHZbA==:fPwHM4gzoDy+xsyEW65LAiMiPELWrpc9tFkzek5cH0E=
```

Calling the same without arguments gives the instructions:

```
java -cp rife2-*.jar rife.tools.StringEncryptor
Encrypts strings for usage with RIFE2.

Usage : java rife.tools.StringEncryptor [-edc] string {encrypted}
  -e  encrypt a string (default)
  -d  decrypt a string if the algorithm support it
  -c  check the validity of the string against an encrypted version
```

You can find a list of supported encryption algorithms in the `StringEncryptor`
documentation.

Only the OBF and OBFU (obfuscation) encryption algorithms support decryption.
All the others (PBKDF2, SHA, MD5, WRP, ...) are one-way algorithms that can only be
used to verify if the provided encrypted password matches the stored encrypted
one, but the clear text version can not be reconstituted once they are
encrypted.

> **NOTE:** as of RIFE2 v1.11, OBF will switch to OBFU for values that its
> original format can't represent, like most text with non-ASCII characters.
> OBFU uses UTF-8, so that it gives the same result on every platform. Values
> that were stored with the OBF prefix keep matching and decrypting.

---

*Next learn more about [Authentication Sessions](Authentication-Sessions)*