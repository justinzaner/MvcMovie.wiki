1) What is the method that creates the initial values in the database?

The seed method.

2) Why is it important to ensure that records are added only when they do not already exist? Under what conditions would records already exist?

It is important to ensure that records are added only when they do not already exist because otherwise you would get duplicate records containing different values for their parameters. If you were using a preexisting database and you wanted to update it, then those records would already exist prior to the migration.

3) What two methods must you run to migrate your database both forwards and backwards?

The Up() and Down() methods.