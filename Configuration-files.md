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
```

#### **`api.yml`**
```yml
apis:
  # Route all requests starting with /api/mysql to mysql database
  - path-prefix: /api/mysql
    datastore: mysql
    mappings:
      - path: /apps/.*                   # Matches [GET,POST,PUT,DELETE,PATCH] /api/mysql/apps/.*
        package: applications.mysql
      - path: /apps/[\d]+               # Matches [GET,POST,PUT,DELETE,PATCH] /api/mysql/apps/[\d]+
        package: applications.mysql
      - path: /apps/[\d]+               # Only matches GET /api/mysql/apps/[\d]+
        package: applications.mysql
        methods:
          - GET
  # All other requests are routed to postgres
  - path-prefix: /api/.*?
    datastore: pg
    mappings:
      - path: /apps/.*
        package: applications.pg
```