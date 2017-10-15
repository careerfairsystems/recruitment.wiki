## Mongo Database

### Starting the Mongo server
```bash
sudo mongod
```
  * The default folder is set to /data/db
  * You may need to create this folder during first time setup

### Connecting using the Mongo client
```bash
mongo
```
 * The mongo automatically connects to the local mongod server by default

```mongo
show dbs
use <chosen database>
```