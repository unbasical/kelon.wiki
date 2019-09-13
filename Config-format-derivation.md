# First draft
![Config derivation](images/config_derivation.jpeg)

# Resulting configuration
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

# Resource-Pools represent all nouns of the REST-API
resource_pools:
  - users
  - followers
  - apps
  - readers
  - right
  - tags
  
# Resource-Pool-Groups help to absorb fuzzy REST-API namings
resource_pool_groups:
  app_rights:                         # Name
    resources:                        # List of contained resource pools
      - readers
      - right

# Resource-Links link Resource-Pools or Resource-Pool-Groups to Entities in Datastores
resource_links:
  - datastore: postgres               # Link's datastore
    schema: users_schema              # Custom schema
    links:                            # Map of all links (to ensure a distinct key set)
      users:                            # Resource-Pool / Resource-Pool-Group
        entity: users                   # Linked entity in datastore
      followers:
        entity: followers
  - datastore: postgres                 # Default schema of datastore is used
    links:    
      apps: 
        entity: apps
      app_rights:
        entity: app_rights
      tags:
        entity: tags

# Join-Paths apply custom linking of API-Paths to Join-Paths in the target datasource
join_paths:
  resources:                          # Define Join-Paths for all resources (Extracted from REST-API)
    apps.tag:                           # Unique Resource-Paths
      - apps                            # Array representing the Join-Path in datastore (!!! ORDER IMPORTANT !!!)
      - app_rights
      - users
      - tags
  entities:                           # Define Join-Paths for all entities (After mapping from Resources is applied)                 
    users.app_tags:                     # Unique Entity-Paths
      - users                           # Array representing the Join-Path in datastore (!!! ORDER IMPORTANT !!!)
      - tags
      - app_tags

entity_schemas:
  appstore:
    datastore: postgres
    entities:
      - users
      - followers
      - app_rights
      - apps
      - app_tags
      - tags

    links:
      users:
        - column: id
          link: 
            followers:
              column: user_id
            app_rights:
              column: user_id
            tags:
              column: creator
            apps:
              column: owner
      apps:
        - column: id
          link:
            app_rights:
              column: app_id
            app_tags:
              column: app_id
      tags:
        - column: id
          link:
            app_tags:
              column: tag_id
```