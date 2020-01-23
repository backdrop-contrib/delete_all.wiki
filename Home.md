Welcome to the delete_all wiki!


## Drush usage

`drush delete-all`
Example: `drush delete-all post`

Delete all nodes, nodes of a specific content type or users.

### Examples:

 - `drush delete-all post` - Delete all post nodes.
 - `drush delete-all all` - Delete nodes of all types.
 - `drush delete-all --reset` - Delete nodes of all types, and reset node, revision and comment counters.
 - `drush delete-all users` - Delete users.

### Options:

 - `--reset`                              Reset counter for node, revision and comment tables.
 - `--roles`                              pick roles

Aliases: `da`
