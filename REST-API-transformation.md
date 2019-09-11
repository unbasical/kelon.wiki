# Introduction
In order to map a REST-Api to an existing data model, we need to find some transformation between them.
In case of a SQL datastore the data model is already (or can easily be transformed) in graph form. This is given by the fact that entities(vertices) are linked by references (edges) to other entities. On the other hand the REST-Api itself is not directly visualizable as graph.

# Graph transformation of REST-APIs
The following Jupyter Notebook (with Sagemath integrated) shows a possible solution to transform a REST-API into a directed graph.

To run the example just use docker:

`docker run -p 8888:8888 -d --name sage sagemath/sagemath-jupyter`

After the container is running open Jupyter Notebook in your [browser](http://localhost:8888) and import [REST-Graph.ipynb](resources/REST-Graph.ipynb)

Run all Cells and you should see the [Fruit Shop API](https://api.predic8.de/shop/docs) from [predict8' example](https://www.predic8.de/rest-beispiel.htm):

![REST example graph](images/REST_example_graph_reflexive.png)

There is also the option to set reflexive edges to false:
![REST example graph](images/REST_example_graph.png)