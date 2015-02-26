# Coding Guidelines

This page show Coral coding guidelines. It's shared between all modules, the rules here apply for all of them.

## Database update
  * when a patch is submitted that requires a DB change, the changes
must be provided in a separate SQL file.
  * when merged, the DB change is appended to the update_\<VERSION\>.sql
file by the merger.