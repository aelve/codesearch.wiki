# Сodesearch Wiki

## Updating packages
- For updating use following arguments: -u -l `(haskell | rust | ruby | javascript)`

If you need to remove old packages - do this only after the update package operation. Otherwise, the user who made the request in the interval between the beginning and the end of the indexing of packages may not receive a response.
Before the update, the need to remove old packages is only in the implementation of NpmSource (in work).