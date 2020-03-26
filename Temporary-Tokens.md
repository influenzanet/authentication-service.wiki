# Temporary Token System


## Database
Temporary tokens will be stored in the following place:

**Database name**: <DB_PREFIX> + "global-infos" <br>
**Collection name**: "temp-tokens"

The "global-infos" database is shared across all the instances, and access is not limited to one or the other country specific instance. To store the temporary tokens at this place is necessary, since we don't know to which instance the request is made at the time when the request is arriving - the information about the instance will be stored in the database. 

The temporary token's database entry contains following attributes:

- `id`: this is the database id of the token's entry. Automatically generated, and won't be used by other services.
- `token <string>`: the actual string value that will be given out (e.g. sent by email, appended to an URL).
- `expiration <int64>`: timestamp (POSIX) after that the token is not valid any more, and can be removed from the database.
- `purpose <string>`: this string defines for what the token was created. It can be used to assign a specific task to a token (e.g. survey-assignement, invitation-link), or retrieve tokens of a user for a given purpose. 
- `userID <string>`: user ID of the person this token is valid for. Can be used for example to temporary login user, for filling out the survey - or assign survey to a person.
- `info <string>`: TODO
- `instanceID <string>`: TODO