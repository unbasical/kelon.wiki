# Introduction
With the possibility of [transforming a REST-API into a directed graph](https://github.com/Foundato/kelon/wiki/REST-API-transformation) in mind, we are now able to find a transformation between the resources from the REST-API and the actual datastore entities.

![API transformation](images/api_transformation.jpeg)
[[View]](https://raw.githubusercontent.com/wiki/Foundato/kelon/images/api_transformation.png)

# Finding the right Join-Path
If it comes to joining entities in the target database, the problem of choosing "the right path" quickly emerges due to the fact that there might exist multiple Join-Paths between two entities.

![Join decision](images/join_decision_making.jpeg)
[[View]](https://raw.githubusercontent.com/wiki/Foundato/kelon/images/join_decision_making.png)

In this case two possible API-Paths are chosen to highlight the problem of finding the "right path".

## Red path
**P1** represents an API call that sets rights for one user on a certain app.
After extracting the Resource-Join (apps.users.rights) from the API-Graph (**G_API**) and projecting the resources to entities, we end up with the following entities we now want to join "somehow".

* apps
* users
* app_rights

After a brief look at the Database-Graph (**G_DB**) we find the marked path **P1** which only consists of the given entities. This indicates that we have found the desired Join-Path.

(The path `users -> tags -> app_tags -> apps` can be safely ignored)

## Green paths
**P1**, **P2** and **P3** represent an API call that filters the list of all apps by a certain tag.
After extracting the Resource-Join (apps.tag) from **G_API** and projecting the resources to entities we get the entities:

* apps
* tags

Now we have three possible paths which both don't only consist of both entities:

1. `apps -> users -> tags`
2. `apps -> app_tags -> tags`
3. `apps -> app_rights -> users -> tags` 


In this case there is no automatic solution for joining the entities automatically. If a single shortest path exists, it could be selected automatically (if you want so).

On the other hand there might be a use case where **P3** should be used for this join because you want ("for some reason" ) to enforce that a user can only filter all apps by a tag that exists in any app he has rights on.

# Join-Path decision (Flowchart)
![Flowchart join decision](images/join_decision_making_flow.png)
[[View]](https://raw.githubusercontent.com/wiki/Foundato/kelon/images/join_decision_making_flow.png)