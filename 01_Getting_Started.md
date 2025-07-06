# Notes:

1. New 4G is a graph database that stores data in a graph data is stored as nodes and relationships instead of tables or documents
2. Graph databases are particularly useful when the connections between data are as important as the data itself
3. The objects are referred to as nodes (vertices) connected by relationships (edges)
4. Neo 4J uses the graph structure to store data and is known as labelled property graph
5. Beta within neo 4J is stored and organised using following:
    * Nodes - Are the circles in a graph, nodes typically represent objects or entities
    * Relationships -
        * Are the lines in the graph
        * Describe how nodes within the graph are connected to each other
        * are directional. A relationship in new 4J connects 2 nodes referred to as the start and end nodes
        * Nodes can have multiple relationships to their nodes
        * Multiple relationships can be used to describe by directional relationships
    * Labels - Nodes are grouped by or categorized using labels.
        * Nodes of the same type would have the same label
        * Labels allow you to distinguish between different types of nodes and filter the graph
        * Nodes can have multiple labels for example Michael is a person and could also be an employee
        * For example person where Michael is a node
        * Another example location where Sweden is there node
 
    * Properties -
        * You can store data against nodes and relationships as properties properties are named key value pairs for example first name last name and position of an employee label and person Micheal node
        * Nodes and relationships can have any number of properties and those of the same type do not have to have the same properties that is neo 4G is schema less
        * Properties have a type integer, boolean, string, list, ETC and can be unique identifiers keys for specific node labels

## Why Graph DB - 
1. tables and no-sql data base becomes slow with increasing data
2. **1736** to present
3. Graph databases have their own query language, GQL, an ISO standard for graph databases.
   1. Cypher is Neo4j’s implementation of GQL. Cypher is a declarative language, meaning the database is responsible for finding the most optimal way of executing that query.
   2. The Cypher syntax
   3. Pattern matching
   4. How to use `MATCH` to read data and `MERGE` to write the record.

How to use MERGE to write data
### Tags: 
`Node` `Lables` `Properties` `Relationships`

### Certifcate: [Fundamental](https://graphacademy.neo4j.com/c/5ccd5bf7-61bf-4301-8de5-6cf6c7e6fb08/)
----------