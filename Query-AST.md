# Description
Each Datastore has the task to translate a so called Query-AST into its native query language.

# AST-Design
![Query-AST](images/Query-AST.png)

It is worth mentioning that the Method Walk of every Node of the Query-AST walks the entire node's subtree (Visitor Pattern) buttom-up & left-right including the calling node as last visit.