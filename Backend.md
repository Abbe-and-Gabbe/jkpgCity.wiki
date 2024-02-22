# Setup

# Models

## StoreModel

### Constructor

The constructor creates a pool for the Maria database with the following configuration:

```js
 this.pool = createPool({
            host: 'db',
            port: 3306,
            user: 'root',
            password: 'password',
            database: 'database_name'
        });

        this.pool.on('error', (err) => {
            console.error('Database error:', err);
        });
```

Future planning says that the pool should be created on a higher level, so that we don't need to create a new pool for every model.

### Functions

#### `getAllStores()`

Returns all stores with async in the following configuration

```json
[
  {
    "id": 1,
    "name": "Albins Skomakeri",
    "url": "albins-skomakeri.se/",
    "district": "Mullsjö"
  },
  {
    "id": 2,
    "name": "Åhlens",
    "url": "ahlens.se/varuhus/jonkoping?utm_source=google&utm_medium=organic&utm_campaign=business_profile&utm_content=website_link",
    "district": "Öster"
  },
  {...}
]
```

Error handling not added yet...