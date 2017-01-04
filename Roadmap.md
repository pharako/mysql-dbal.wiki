## Features
* Add [`REPLACE INTO` functionality](https://dev.mysql.com/doc/refman/5.7/en/replace.html)

## Documentation
Add more documentation:
* ~~document parameters passed to `upsert()`~~
* ~~document risks of upsert~~
* document the fact that, as long as types are passed in function calls, parameters will be bound out of the box
* document the fact that, by using a DBAL that contains specific functionality for MYSQL, you lose the abstraction that comes with Doctrine (the "A" in "DBAL")