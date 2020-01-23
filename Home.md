Welcome to the delete_all wiki!


## Drush usage

`drush delete-all`
Example: `drush delete-all post`

Delete all nodes, nodes of a specific content type or users.

### Examples:

 - `drush delete-all post` - Delete all post nodes.
 - `drush delete-all all` - Delete nodes of all types.
 - `drush delete-all --reset` - Delete nodes of all types, and reset node, revision and comment counters.
 - `drush delete-all users` - Delete all users.
 - `drush delete-all users --roles` - Delete all users of a role you will select in the next step.
 - `drush delete-all users --roles norole` - Delete all users with no role.
 - `drush delete-all users --roles editor` - Delete all users with the editor role.

### Options:

 - `--reset`                              Reset counter for node, revision and comment tables.
 - `--roles`                              pick roles

Aliases: `da`
