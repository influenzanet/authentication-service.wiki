# Temporary Token System


## Database
Temporary tokens will be stored in the following place:

**Database name**: <DB_PREFIX> + "global-infos" <br>
**Collection name**: "temp-tokens"

The "global-infos" database is shared across all the instances, and access is not limited to one or the other country specific instance. To store the temporary tokens at this place is necessary, since we don't know to which instance the request is made at the time when the request is arriving - the information about the instance will be stored in the database. 

The temporary token's database entry contains following attributes:

- `id`: this is the database id of the token's entry. Automatically generated, and won't be used by other services.
- `token`: TODO
- `expiration`: TODO
- `purpose`: TODO
- `userID`: TODO
- `info`: TODO
- `instanceID`: TODO