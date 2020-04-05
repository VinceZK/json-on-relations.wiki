Data element adds business semantics to elementary data types and data domains.
With business semantic, mostly it can be referred as label texts, 
because label texts are usually the first semantic meaning to users. 
Besides, there could be other semantic information like long texts, search helps, context parameters, and so on. 

Data element provides a layer of re-usability on business level.
Business semantics can be transferred to attributes by assigning data elements 
when creating relations, entities, or relationships.
The semantics takes effect in both storage layer and presentation layer.

## Create Data Element
In the modeling tool, go to the 'Data Element' tab. 
The left list shows the 10 latest data elements in the system. 
You can run a fuzzy search which filters in names and descriptions.
Click the '+' button on the top right, you can create a new data element. 

You must give a unique name to your data element. 
Optionally, you may also give some description.
You can either create a data element based on a data domain,
or based on an elementary data type. 
Currently, we provide following elementary data types: 
char, integer, boolean, decimal, string, binary, date, and timestamp. 
They can be mapped to the MySQL data types(boolean is mapped to tiny int).