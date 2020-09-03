## Version System

The version system used by the program is [Semantic Versioning](https://semver.org/). Therefore the format should look like `X.Y.Z`. Each number means a different level of depth in back end updates for example:

### `X` Updates:
When there is an update where this number changes that means that the core system for database reading has been altered to such a degree that databases created in the past will no longer work correctly. Therefore meaning all databases will need to be adjusted to the new format and re-published to the repository to allow for the databases to be used again in new versions of the program. These updates will be rare and will typically bring huge boosts to functionality for the system.

### `Y` Updates:
When there is an update where this number changes that means new options for the database config have been added. This will allow for greater functionality and detail with the program these sorts of updates do not and will not stop older databases from working. However it is still advisable to update databases to allow for the new options to be used by your database which may lead to much better quality calculations and the ability to add more complexity to the database.

### `Z` Updates:
When there is an update where this number changes that normally means that bugs have been fixed as well as small features and optimizations having been conducted and in some cases new databases added. There will also be no reason for databases to ever need any changes as any of these updates will not affect databases. It however is advisable to update to new versions as they may expand on existing databases, improve performance, fix bugs and add new databases.