# Introduction
With the possibility of [transforming a REST-API into a directed graph](https://github.com/Foundato/kelon/wiki/REST-API-transformation) in mind, we are now able to find a transformation between the resources from the REST-API and the actual datasource entities.

![API transformation](images/api_transformation.jpeg)

# Finding the right Join-Path
If it comes to joining entities in the target database, the problem of choosing "the right path" quickly emerges due to the fact that there might exist multiple Join-Paths between two entities.

![Join decision](images/join_decision_making.jpeg)

# Join-Path decision (Flowchart)
![Flowchart join decision](images/join_decision_making_flow.png)