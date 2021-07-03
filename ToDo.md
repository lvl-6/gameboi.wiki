This is a non-exhaustive list of some of the less obvious things I plan on doing...

## DB Code Optimisation
* Create a "query builder" or store the queries as strings in database.py instead of hardcoded strings.
* Look into the benefits and drawbacks of using more joins!
* Return the results as a list (or list of lists where each row returned is a list) and process them separately rather than setting member vars in the same function as the query.
* Combine these three efforts to make calls to the database more generic and minimal.
* This means there will be significantly less calls to the database, which will be important for performance as it begins to pick up users.

## Fix Potential Issues
* Have a good look at the `__eq__` and `__hash__` functions of the Session class and make sure it's all good.

## Other Cleanup
* Either find a specific use for GameList or remove it and replace with a simple list at some point.

## Documentation
* Set up an automatic documentation system for the database.