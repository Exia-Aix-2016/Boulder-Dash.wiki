# DATABASE MODELIZATION

## MCD
![MLD](https://exia-aix-a1.github.io/Boulder-Dash/Wiki/img/MCD.png)

***
## MLD
![MLD](https://exia-aix-a1.github.io/Boulder-Dash/Wiki/img/MLD.png)
***
#### explanations

We have two tables.
* The first one, the Map table, will contain the name of the map (primary key) and its dimensions (width, height)
* The second, the ObjectType table, will contain the different types of elements (primary key) that will compose the Map (Dirt, Rock, Monsters, character, Diamond, Wall).

Finally, these two tables are not linked by the ObjectMap relation that will contain the primary key of the Map table, that of the ObjectType table, and this key will additionally be composed of the x and y coordinates (avoids redundancy of entry in the Table).
***
## CUSTOMIZATION DATABASE
* Updating or deleting an entry in Map is propagated in ObjectMap : 
```sql 
ObjectMap_Map_MapName_fk FOREIGN KEY (MapName) REFERENCES Map (MapName) ON DELETE CASCADE ON UPDATE CASCADE
```
* The update of an Object Type entry is propagated in ObjectMap the deletion will be blocked : 
```sql 
ObjectMap_ObjectType_TypeObject_fk FOREIGN KEY (TypeObject) REFERENCES ObjectType (TypeObject) ON UPDATE CASCADE
```
***