## Tests
Add more tests:
* make sure basic functionality (API provided by `Doctrine\DBAL\Connection`, like `delete()` and `executeUpdate()`) still works as expected
* create upsert tests that purposefully break tables with multiple indexes
* document parameters passed to `upsert()`
* document risks of upsert
* document the fact that, as long as types are passed in function calls, parameters will be bound out of the box
* document the fact that, by using a DBAL that contains specific functionality for MYSQL, you lose the abstraction that comes with Doctrine (the "A" in "DBAL")

## Travis CI
Check if tests are passing in [Travis](https://travis-ci.org/).