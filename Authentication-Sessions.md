Once [credentials](Credentials) are validated, RIFE2 can create an
authentication session that provides access to protected resources. Each
authentication session creates a unique identifier that can be used to
retrieve it later, and will automatically expire after a certain time of
inactivity.

The `SessionManager` is in charge of managing authentication sessions and
provides all the methods necessary for this, here's a few of them:

```java
startSession(long userId, String authData,      // Starts a new session and returns an authId
             boolean remembered);               // indicating whether it was remembered or not
isSessionValid(String authId, String authData); // Verifies if a session is valid
continueSession(String authId);                 // Continues an already active session
eraseSession(String authId);                    // Completely removes an authentication session
wasRemembered(String authId);                   // Checks if a session was created from remembered data
eraseUserSessions(long userId);                 // Removes all authentication sessions for a user
eraseAllSessions();                             // Removes all sessions
getSessionUserId(String authId);                // Retrieves the user id for a session
listSessions(ListSessions processor);           // Lists the active sessions
setSessionDuration(long milliseconds);          // Sets the maximum time that a user can stay inactive
setRestrictAuthData(boolean flag);              // Restricts session validity to the same auth data or not
```

## Remembered sessions

RIFE2 can keep track of another set of IDs that can be used to remember an
authenticated user in order to log them in automatically.

A `RememberManager` is responsible for coupling a user ID to an expiring
remember ID. This remember ID is typically stored in a cookie in the browser and
also expires after a certain duration, though usually much longer than the
authentication ID. When a user is remembered, the remember ID
should be erased after using it once, creating a new one immediately and sending
it to the client. This ensures that each remember ID can only be used once.

Here are some of the `RememberManager` methods:

```java
createRememberId(long userId);          // Create a new remember ID
getRememberedUserId(String rememberId); // Retrieves the user ID for a remember ID
eraseRememberId(String rememberId);     // Removes one particular remember ID
eraseUserRememberIds(long userId);      // Removes all remember IDs for a particular user
eraseAllRememberIds();                  // Removes all available remember IDs
setRememberDuration(long milliseconds); // Sets the maximum time that a remember ID can be used
```

`DatabaseRemember` only stores a hash of each remember ID, so the IDs can't be
read from a copy of the database. IDs that were stored by an earlier version
keep working until they're used or expire.

> **NOTE:** the hashes, and refusing an expired ID before it's purged, are
> available as of RIFE2 v1.11.

## Session validation

The last piece of the authentication management is the `SessionValidator`

A `SessionValidator` is essentially a bridge between a
`CredentialsManager` and a `SessionManager`. The validity of a session is often
dependent on external attributes which define the context for a valid session
that goes beyond a valid session ID.

Typical scenarios can for instance be:

* a user can become blocked during an active session,
* a user is a member of different groups (roles) and only has access to certain
  resources when being part of a particular group,
* a user needs to provide information at the first valid log-in, without
  providing this information the user can't access any of the resources in the
  application.

All these scenarios require additional information and additional processing
that are often specific to each implementation of a `CredentialsManager`.

Since any `CredentialsManager` can be combined with any `SessionManager`,
performance would often not be optimal.

For example, if the credentials and the session information are stored in the
same database. Completely isolating all functionalities would cause more
database queries to be executed than what's really needed. By implementing
the combined functionality of verifying a valid authentication session in a
`SessionValidator`, only one query can be used to provide the same results.
Thus, dramatically increasing performance.

The `SessionValidator` has two main methods:

```java
validateSession(String authId, String authData, // Validates an existing authentication session
                SessionAttributes attributes);  // against a set of attributes defining the context
isAccessAuthorized(int id);                     // Indicates if the provided identifier is considered valid
```

The `validateSession` method is typically executed for each access to a secured
resource, performance is thus of critical importance. It returns an
implementation-dependent number that indicates the validation state of the
session. This allows the authentication to go beyond _valid_ or
_invalid_. Additional states like for example : _blocked_, _initial login_ and
_disabled_, can be used by returning different constants.

## Standard implementations

This was a lot of information, luckily RIFE2 provides two complete
implementations of these managers, one for in-memory use and one for database
backends. Most common authentication scenarios can be addressed with RIFE2's
implementations and only require you to set up which routes you want to protect
and how to login users.

Programs that call your site don't use a session. They send a token with each
request, which is explained in
[Tokens for programs](Protected-Routes#tokens-for-programs).

---

*Next learn more about [CSRF Protection](CSRF-Protection)*