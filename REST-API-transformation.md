# Introduction
In order to map a REST-Api to an existing data model, we need to find some transformation between them.
In case of a SQL datastore the data model is already (or can easily be transformed) in graph form. This is given by the fact that entities(vertices) are linked by references (edges) to other entities. On the other hand the REST-API itself is not directly visualizable as graph.

# Graph transformation of REST-APIs
The following Jupyter Notebook (with Sagemath integrated) shows a possible solution to transform a REST-API into a directed graph. This is achieved bei either entering a manual API-Spec or pulling a valid JSON-Definition which has to be conform with the [OpenAPI Spec](https://swagger.io/docs/specification/about/).

To run the example just use docker:

`docker run -p 8888:8888 -d --name sage sagemath/sagemath-jupyter`

After the container is running open [Jupyter Dashboard](http://localhost:8888) in your browser and import [REST-Graph.ipynb](resources/REST-Graph.ipynb)

Run all Cells and you should see the [Fruit Shop API](https://api.predic8.de/shop/docs) from [predict8' example](https://www.predic8.de/rest-beispiel.htm):

![REST example graph](images/REST_example_graph_reflexive.png)
[[View]](https://raw.githubusercontent.com/wiki/Foundato/kelon/images/REST_example_graph_reflexive.png)

There is also the option to set reflexive edges to false:
![REST example graph](images/REST_example_graph.png)
[[View]](https://raw.githubusercontent.com/wiki/Foundato/kelon/images/REST_example_graph.png)

To get a better overview of the different APIs, the graph labels can also set to the entire URL of the request.
This is very supportive when you want to find longer paths of an endpoint:
![REST example graph colored](images/REST_example_graph_colored_full.png)
[[View]](https://raw.githubusercontent.com/wiki/Foundato/kelon/images/REST_example_graph_colored_full.png)

Even better on the reduced graph:
![REST example graph colored](images/REST_example_graph_colored.png)
[[View]](https://raw.githubusercontent.com/wiki/Foundato/kelon/images/REST_example_graph_colored.png)