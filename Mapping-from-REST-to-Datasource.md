# Introduction
With the possibility of [transforming a REST-API into a directed graph](https://github.com/Foundato/kelon/wiki/REST-API-transformation) in mind, we are now able to find a transformation between the resources from the REST-API and the actual datasource entities.

![API transformation](images/api_transformation.jpeg)

# Finding the right Join-Path
If it comes to joining entities in the target database, the problem of choosing "the right path" quickly emerges due to the fact that there might exist multiple Join-Paths between two entities.

![Join decision](images/join_decision_making.jpeg)

In this case two possible API-Paths are chosen to highlight the problem of finding the "right path".

## P1 (red color)
P1 represents an API call that sets rights for one user on a certain app.
After extracting the Resource-Join (apps.users.rights) from the API-Graph (G_API) and projecting the resources to entities, we end up with the following entities we now want to join "somehow".

* apps
* users
* app_rights

After a brief look at the Database-Graph (G_DB) we find the marked path P1 which only consists of the given entities. This indicates that we have found the desired Join-Path.

## P2 (green color)
P2 represents an API call that filters the list of all apps by a certain tag.

# Join-Path decision (Flowchart)
![Flowchart join decision](images/join_decision_making_flow.png)