# First draft
![Config derivation](images/config_derivation.jpeg)

# Resulting configuration

#### **`datastores.yml`**
```yml
# Datastores to connect to
datastores:
  postgres:
    type: postgres
    connection:
      host: "localhost"
      port: 5432
      database: postgres
      user: postgres
      password: SuperSecure
    metadata:
      default_schema: default
  local-json:
    type: file
    connection:
      location: ./data/local-data.json
    metadata:
      in_memory: true

# Entity-Schemas define the structure of the entities of one schema inside a datastore
entity_schemas:
  postgres:                             # Target datastore
    appstore:                           # Target schema              
      entities:                         # List of all entities of the schema
        - users
        - followers
        - app_rights
        - apps
        - app_tags
        - tags
      links:                            # Link an entity's column to a set of other entities
        users:                          # Table users
          - column: id                  # Column id
            link:                       
              followers:                # Has foreign key constraint on table: [followers], column: [user_id]
                column: user_id         # Resulting join would be: SELECT * FROM <schema>.users u
              app_rights:               #                                JOIN <schema>.followers f ON u.id == f.user_id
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

#### **`api.yml`**
```yml
# Assign all Resources to a specific datasource
postgres:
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
    appRights:                        # Name
      resources:                      # List of contained resource pools
        - readers
        - right

  # Resource-Links link Resource-Pools or Resource-Pool-Groups to Entities in Datastores
  resource_links:
    users: users                      # <Resource-Pool / Resource-Pool-Group>: Entity
    followers: followers
    apps: apps
    appRights: app_rights
    tags: tags

  # Join-Paths apply custom linking of API-Paths to Join-Paths in the target datasource
  join_paths:
    resources:                        # Define Join-Paths for all resources (Extracted from REST-API)
      apps.tag:                         # Unique Resource-Paths
        - apps                          # Array representing the Join-Path in datastore (!!! ORDER IMPORTANT !!!)
        - app_rights
        - users
        - tags
    entities:                         # Define Join-Paths for all entities (After mapping from Resources is applied)                 
      users.app_tags:                   # Unique Entity-Paths
        - users                         # Array representing the Join-Path in datastore (!!! ORDER IMPORTANT !!!)
        - tags
        - app_tags
```