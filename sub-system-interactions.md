# 1. Clustering of sub-function and functions in to sub system in glass box/ funtion tree
 ![FUNCTION TREE 2](https://user-images.githubusercontent.com/54389096/65945805-62f22b80-e452-11e9-9ad9-beed09167da0.png)


## IDENTIFIED LIST OF SUBSYSTEMS

|SL NO|SUB SYSTEMS NAME|
|--|--|
|1|Locomotion unit|
|2|Loading and unloading unit|
|3|sensing unit|





##  SUB SYSTEM INTERACTIONS

### Interaction details

###  *Material interactions:Solids,Liquids and gases that flow from one subsystem to next

###  * Energy interactions:Energies that must be transmitted or shielded between subsystems

### * Data interactions:Signals that must be processed from one subsystem to the next

### * Spatial interactions:Geometrical dimensions,degrees of freedom,tolerances and constraints that must be maintained between the subsystems














 
|  |  |Loading and unloading unit|Sensing unit|
|--|--|--|--|
|locomotion unit|Material|yes|no|
|  |Energy|yes|yes|
|  |Data|no|yes|
|  |Spatial|Yes|no|


*Their is a material transfer between loading,unloading and locomotion unit.With conversion of energy from electrical energy into mechanical energy loading and unloading occurs.We can achieve locomotion through wheels.Their is a physical connection between loading and unloading and locomotion




|  |  |locomotion unit|sensing unit|
|--|--|--|--|
|Loading and unloading unit|Material|yes|no|
|  |Energy|yes|yes|
|  |Data|no|yes|
|  |Spatial|yes|no|

*Their is a material transfer between loading and unloading and locomotion unit.As the battery is connected their is conversion of electrical energy into mechanical energy.Their is a physical connection between loading and unloading and locomotion through which goods can be loaded and unloaded.As their is input given in the form of  coding through which loading and unloading occurs





|  |  |loading and unloading unit|locomotion unit|
|--|--|--|--|
|Sensing|Material|no|no|
|  |Energy|no|no|
|  |Data|yes|yes|
|  |Spatial|yes|yes|

*It requires data in the form of program or codes or through arduino to load and unload the goods.Their is a connection between sensing and loading and unloading through arduino
