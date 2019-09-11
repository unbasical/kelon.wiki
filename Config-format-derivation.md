# First drafts
![Config derivation](images/config_derivation.png)

# Resulting configuration yml
```yml
# Datastores to connect to
datastores:
  postges:
    host: "localhost"
    port: 5432
    database: posgres
    user: postgres
    password: SuperSecure
    default_schema: default
  local-json:
    location: ./data/local-data.json
    in_memory: true

# Resource pools represent all nouns of the REST-API
resource_pools:
  - users
  - followers
  - apps
  - readers
  - right
  - tags
  
# Resource pool groups help to absorb fuzzy REST-API namings
resource_pool_groups:
  app_rights:                         # Name
    resources:                        # List of contained resource pools
      - readers
      - right

resource_links:
  - datastore: postgres               # Link's datastore
    schema: users_schema              # Custom schema
    links:                            # Map of all links (to ensure a distinct key set)
      users:                            # Resource-Pool / Resource-Pool-Group
        entity: users                   # Linked entity in datastore
      followers:
        entity: followers
  - datastore: postgres
    links:    
      apps: 
        entity: apps
      app_rights:
        entity: app_rights
      tags:
        entity: tags

```