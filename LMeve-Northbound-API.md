LMeve offers a JSON API to access data that can be useful to other third party apps.

## Usage

http://lmevehost.com/api.php?endpoint=ENDPOINT&key=KEY[&params=params]

## ENPOINT can be one of the following:

### MATERIALS
* key (string) - mandatory, LMeve Northbound API Key
* typeID (int) - mandatory, typeID of the item
* meLevel (int) - optional, ME level (0-10)

**Example output**

typeID=653 melevel=0

`[{"typeID":"34","typeName":"Tritanium","quantity":82222,"melevel":0,"consumed":"0"},{"typeID":"35","typeName":"Pyerite","quantity":9333,"melevel":0,"consumed":"0"},{"typeID":"36","typeName":"Mexallon","quantity":3889,"melevel":0,"consumed":"0"},{"typeID":"37","typeName":"Isogen","quantity":667,"melevel":0,"consumed":"0"},{"typeID":"38","typeName":"Nocxium","quantity":133,"melevel":0,"consumed":"0"},{"typeID":"39","typeName":"Zydrine","quantity":44,"melevel":0,"consumed":"0"},{"typeID":"40","typeName":"Megacyte","quantity":6,"melevel":0,"consumed":"0"}]`

### TASKS

* key (string) - mandatory, LMeve Northbound API Key
* characterID (int) - optional, characterID of the character whose tasks we want to view

**Example output**

`[{"name":"Lukas Rox","characterID":"816121566","typeName":"Reinforced Bulkheads I","typeID":"1333","activityName":"Manufacturing","activityID":"1","taskID":"792","runs":"1500","taskCreateTimestamp":"2014-12-22 08:51:02","singleton":"0","runsDone":"1500","jobsDone":"3","jobsSuccess":"1500","jobsCompleted":"3","runsCompleted":"1500"},{"name":"Lukas Rox","characterID":"816121566","typeName":"Reinforced Bulkheads II Blueprint","typeID":"1336","activityName":"Invention","activityID":"8","taskID":"790","runs":"330","taskCreateTimestamp":"2014-12-22 08:50:11","singleton":"0","runsDone":"330","jobsDone":"10","jobsSuccess":"172","jobsCompleted":"10","runsCompleted":"330"},{"name":"Lukas Rox","characterID":"816121566","typeName":"Reinforced Bulkheads II","typeID":"1335","activityName":"Manufacturing","activityID":"1","taskID":"789","runs":"1500","taskCreateTimestamp":"2014-12-22 08:50:11","singleton":"0","runsDone":"1499","jobsDone":"151","jobsSuccess":"1499","jobsCompleted":"151","runsCompleted":"1499"}]`

### INVTYPES

* key (string) - mandatory, LMeve Northbound API Key
* typeID (int) - mandatory, typeID of the item

### INVGROUPS

* key (string) - mandatory, LMeve Northbound API Key
* groupID (int) - optional, groupID to show
* categoryID (int) - optional, categoryID to show

### INVCATEGORIES

* key (string) - mandatory, LMeve Northbound API Key
* categoryID (int) - optional, categoryID to show

### GRAPHICID

* key (string) - mandatory, LMeve Northbound API Key
* typeID (int) - mandatory, typeID of the item

### ALLGRAPHICIDS

Obsolete endpoint - do not use

### GRAPHICIDS

* key (string) - mandatory, LMeve Northbound API Key
* groupID (int) - optional, groupID to show
