Deriva-py provides a streamlined interface to ERMRest, which is the Deriva data catalog.  Underneath the covers, ERMRest is a RESTful web service with a rich, resource focused API.  Deriva-py provides access to that interface via python.

The deriva-py interface has been designed to enable navigation through interlinked entity/relationship (ER) models, with the ability to retrieve and update both entities and relations. The library also contains features to explore the underlying data model, and has been designed to integrate with command completion in the python user interface to facilitate interactive exploration of a Derviva data model.

# Assets and the ERMrest Entity/Relation Model

Deriva is build around the idea that an investigation will consist of many different types of _data assets_ that may have complex relationships between one another.  For example, in a gene expression experiment, we might have multiple tissue samples from an organism with a specific genetic sequence, each with histology (i.e. image) data.  We might take multiple pieces of tissue from each sample, run multiple RNA-Sequence experiments on each (known as replicates), and then do analysis on each of those to determine expression levels for a set of genes.  So in addition to having the RNA-Seq, Imagining, Sequence, and expression data, we need to know how all of these data files, which we call _assets_ are related to one another.  In Dervia, we can represent these connections using an Entity/Relationship (ER) model in which an entity such as an **Experiment** is related to other entities, such as RNA-Seq-Run, or assets, such as an image file.

In Deriva, we refer to the ER model that describes the connections as a data model. Data models are stored in a web service called ERMRest. Within ERMRest, each entity and relation is a web _resource_ and we can create, query, update, or delete elements of the data model, or specific entities or relations within that model via web operations.

A frequent need is to find a set of entities that are related to a known entity.  For example, we may want to find all of the RNA-Seq files that are associated with a specific experiment, which would require we find all of the RNA-Seq runs, and for each of these, find all of the replicates, and for each replicate, all of the RNA-Seq files.  Alternatively, for a given RNA-Seq file, we might want to find the images that we have for the sample in which the RNA came from.  One of the powerful features of ERMRest is that it can introspect the data model and in many cases, locate the desired entities by simply specifying the _path_ through the model, e.g. 

    RNA-Seq-File -> RNA-Seq-Replicate -> RNA-Seq-Run->Experiment -> Images

One powerful feature of ERMRest is that in can navigate though a relationship in either direction.  So 

     Images ->Experiment->RNA-Seq-Run->RNA-Seq-Replicate->RNA-Seq-FIle

works as well

## ERMRest Resources

All data is ERMRest is organized into a four level hierarchy.  At the top is a **catalogs** which is a container that holds all other data.  An ERMRest server may house multiple catalogs.  Each catalog is identified by a catalog number, which is an integer.

Each catalog can contain one or more **schema**. The schema describes a ER model.  Schema are namespaces and don't have to be self contained.  A relation can refer to entities in two different schema.

Within a schema, we can define one or more entities by identifying the entities name, and the set of attributes that as associated with the entity.  An entity definition is like a table in a SQL database, with columns being the attributes.

Finally, an ERMRest model defines a set of relationships. Relationships in ERMRest are typically explicitly declared using __foreign_key__ declarations.  ERMRest uses these declarations to introspect the model and streamline navigation. 

## Entity Sets

Unlike SQL database queries, an ERMRest query always returns an Entity Set.  There are never duplicates.  In any ERMRest request, there are a set of entity attributes that are used to uniquely identify the the instance of the entity.  Often, these will be just the attributes used to define the entity in the schema, in which case the entity is already unique.  However, in cases where you may be altering the attributes to be used,  this can has some unexpected consequences if one is not careful:
* If you return a subset attributes (i.e. project), ERMRest will use the remaining identifying attributes to create a set and will not include multiple copies of the same attribute values. So if I have A,B,1 and A,B,2 and only use the first two columns, ERMRest will return a single entity: A,B.
* If you add an attribute to an entity as part of a query, and you have more then one value (e.g. A,B,1 and A,B,2), ERMRest will turn this into a set based on the identifying attributes, and a selection of the _first_ value of the remaining attributes.  So for this example, ERMRest may return A,B,1 **OR** A,B,2, unless the result is explicitly sorted.

We note that the behavior of ERMRest is the same as in SQL if every SELECT statement always included a **DISTINCT ON** expression.

# API Functions

We will now describe the Deriva-py interface to ERMrest in detail.  However, the following high-level summary will be useful:
1. Always expect a set.  In cases where the project part of the interface converts multiple valued attributes into single values, be careful as you will get arbitrary values.
2. We have two ways to specify set of what: __path expressions__ and __group expressions__.  In a path expression, it is always a set of the last thing in the path (or the subset of the attributes of the last thing in the path).  In a group expression, the set is determined by the attributes listed.
3. You construct path expressions using .link() operators, you construct groups using .join(), you are not allowed to mix the two.
4. In both cases, you can steer the relationships by using an optional `ON=` parameter.  In both cases, you can name the entity using the optional `AS=` parameter.


## Connecting to an ERMRest Server


## Selecting Entity Attributes

Describe select function.

## Aliasing

Describe aliases

# Identifying Entities with Group Expressions

An ERMRest group expression allows you to identify a set of entities by enumerating a set of entity types and the desired relationships between those entities.  The resulting entity set is constructed by specifying the desired attributes from each entity.  

A group expression behaves like a FROM clause in a SQL statement combined with a DISTINCT ON.

# Identifying Entities With Path Expressions 

ERMRest provides a method for identifying a specific set of entity by specifying that path from entity to entity. In many cases, ERMRest can figure out the relationship by model introspection and no additional information is required beyond the order to go from entity to entity.  ERMRest also lets you steer the navigation through the ER model, by telling it which relationship, or instances of a relationship to follow. In many instances a path expression can be a simpler and more intuitive way of navigating through a model to identify the desired entities then using a group expression.

Describe the idea of navigating an ERMRest path here.  .next()/.link()

In path based navigation, unlike a join, order counts!!
The final select operation operates on the _last_ entity in the path.  In practice, this means that the entity set is created using the identifying attributes for the last entity in the path.  
The final select can reference attributes from entities that appear along the path. If these only have a single value, then the results will be as expected.  However, if there are more than one value for these, it is important to remember that the set will be formed based on the attributes of the _last_ entity in the path and just one of the values of the other attributes will be used.  This can lead to unexpected results unless you construct your path carefully.
