To access the database from the client, we have 8 files accessible from `src/firebase` that hold methods to access the database.

- `auth.js`: functions used to authenticate and log a user in
- `classes.js`: A class for a User and a Property, which can be filled in by the database data
- `filtering.js`: a class for filtering roommates and properties based on selected attributes
- `firebaseConfig.js`: holds the public API keys and initializes Firebase
- `propertyDb.js`: functions to access the database of properties (for example, get all properties, retrieving by property ID, and so on)
- `requestUser.js`: functions to handle user friend requests
- `userDb.js`: functions to access the user database (for example, getting a user by id)
- `userLikedProperties.js`: functions used to see what properties a user has liked, and what users have liked a property