LMeve offers a JSON API to access data that can be useful to other third party apps, such as Evernus or Jeremy.

Key must be generated in LMeve GUI. Go to "Settings" -> "LMeve Northbound API", and then click "Create key".

## Usage

`http://lmevehost.com/api.php?key=<API-KEY>&endpoint=<ENDPOINT>[&params=params]`

## ENPOINT can be one of the following:

### MATERIALS
* key (string) - mandatory, LMeve Northbound API Key
* typeID (int) - mandatory, typeID of the item
* meLevel (int) - optional, ME level (0-10)

**Example output**

`api.php?key=<API-KEY>&endpoint=MATERIALS&typeID=653&meLevel=10`

`[{"typeID":"34","typeName":"Tritanium","quantity":74000,"melevel":"10","consumed":"0"},{"typeID":"35","typeName":"Pyerite","quantity":8400,"melevel":"10","consumed":"0"},{"typeID":"36","typeName":"Mexallon","quantity":3500,"melevel":"10","consumed":"0"},{"typeID":"37","typeName":"Isogen","quantity":600,"melevel":"10","consumed":"0"},{"typeID":"38","typeName":"Nocxium","quantity":120,"melevel":"10","consumed":"0"},{"typeID":"39","typeName":"Zydrine","quantity":40,"melevel":"10","consumed":"0"},{"typeID":"40","typeName":"Megacyte","quantity":5,"melevel":"10","consumed":"0"}]`

### TASKS

* key (string) - mandatory, LMeve Northbound API Key
* characterID (int) - optional, characterID of the character whose tasks we want to view

**Example output**

`api.php?key=<API-KEY>&endpoint=TASKS&characterID=816121566`

`[{"name":"Lukas Rox","characterID":"816121566","typeName":"Reinforced Bulkheads I","typeID":"1333","activityName":"Manufacturing","activityID":"1","taskID":"792","runs":"1500","taskCreateTimestamp":"2014-12-22 08:51:02","singleton":"0","runsDone":"1500","jobsDone":"3","jobsSuccess":"1500","jobsCompleted":"3","runsCompleted":"1500"},{"name":"Lukas Rox","characterID":"816121566","typeName":"Reinforced Bulkheads II Blueprint","typeID":"1336","activityName":"Invention","activityID":"8","taskID":"790","runs":"330","taskCreateTimestamp":"2014-12-22 08:50:11","singleton":"0","runsDone":"330","jobsDone":"10","jobsSuccess":"172","jobsCompleted":"10","runsCompleted":"330"},{"name":"Lukas Rox","characterID":"816121566","typeName":"Reinforced Bulkheads II","typeID":"1335","activityName":"Manufacturing","activityID":"1","taskID":"789","runs":"1500","taskCreateTimestamp":"2014-12-22 08:50:11","singleton":"0","runsDone":"1499","jobsDone":"151","jobsSuccess":"1499","jobsCompleted":"151","runsCompleted":"1499"}]`

### INVTYPES

* key (string) - mandatory, LMeve Northbound API Key
* typeID (int) - mandatory, typeID of the item

**Example Output**

`api.php?key=<API-KEY>&endpoint=INVTYPES&typeID=653`

`{"typeID":"653","groupID":"28","typeName":"Wreathe","description":"The Wreathe is an old ship of the Minmatar Republic and one of the oldest ships still in usage. The design of the Wreathe is very plain, which is the main reason for its longevity, but it also makes the ship incapable of handling anything but the most mundane tasks.","mass":"10000000","volume":"225000","capacity":"2900","portionSize":"1","raceID":"2","basePrice":"656292.0000","published":"1","marketGroupID":"82","chanceOfDuplicating":"0.07","averagePrice":"777622.39","traits":[{"typeID":"653","skillID":"-1","bonus":"90","bonusText":"reduction to effective distance traveled for jump fatigue","unitID":"105","displayName":"%"}],"bonuses":[{"typeID":"653","skillID":"3341","bonus":"5","bonusText":"bonus to ship cargo capacity","unitID":"105","displayName":"%"},{"typeID":"653","skillID":"3341","bonus":"5","bonusText":"bonus to ship inertia modifier","unitID":"105","displayName":"%"}],"attributes":[{"valueFloat":null,"valueInt":"0","displayName":"Item Damage","description":"current damage dealt to module"},{"valueFloat":"2250","valueInt":null,"displayName":"Structure Hitpoints","description":"The maximum hitpoints of an object."},{"valueFloat":"200","valueInt":null,"displayName":"Powergrid Output","description":"power output of power core"},{"valueFloat":"5","valueInt":null,"displayName":"Low Slots","description":"The number of low power slots on the ship."},{"valueFloat":"5","valueInt":null,"displayName":"Medium Slots","description":"tbd"},{"valueFloat":"2","valueInt":null,"displayName":"High Slots","description":"tbd"},{"valueFloat":null,"valueInt":"0","displayName":"Power Load","description":"Current load of power core"},{"valueFloat":"140","valueInt":null,"displayName":"Maximum Velocity","description":"Maximum velocity of ship"},{"valueFloat":"320","valueInt":null,"displayName":"CPU Output","description":"CPU output of ship"},{"valueFloat":null,"valueInt":"0","displayName":"CPU Load","description":"CPU load of ship"},{"valueFloat":"207500","valueInt":null,"displayName":"Capacitor Recharge time","description":"Amount of time taken to fully recharge the capacitor."},{"valueFloat":"0.81","valueInt":null,"displayName":"Inertia Modifier","description":"The agility of the object."},{"valueFloat":"35000","valueInt":null,"displayName":"Maximum Targeting Range","description":"Maximum range at which the scanner can lock a target."},{"valueFloat":null,"valueInt":"0","displayName":"Launcher Hardpoints","description":"The number of remaining unused launcher slots."},{"valueFloat":null,"valueInt":"1","displayName":"Turret Hardpoints","description":"Remaining number of unused turret slots on the ship."},{"valueFloat":"1","valueInt":null,"displayName":"Structure Kinetic Damage Resistance","description":"damage multiplier vs. kinetic damagers."},{"valueFloat":"1","valueInt":null,"displayName":"Structure Thermal Damage Resistance","description":"damage multiplier vs. thermal."},{"valueFloat":"1","valueInt":null,"displayName":"Structure Explosive Damage Resistance","description":"damage multiplier vs. explosive damagers."},{"valueFloat":"1","valueInt":null,"displayName":"Structure EM Damage Resistance","description":"Electro magnetic damage multiplier for shield and armor. Represented as \"% Resistance\" in the UI."},{"valueFloat":null,"valueInt":"3341","displayName":"Primary Skill required","description":"The type ID of the skill that is required."},{"valueFloat":null,"valueInt":"2","displayName":"Maximum Locked Targets","description":"Maximum number of locked targets that the character or their ships electronics can handle at any given time.  Both have individual limits which apply separately."},{"valueFloat":"0","valueInt":null,"displayName":"RADAR Sensor Strength","description":"Radar strength."},{"valueFloat":"7","valueInt":null,"displayName":"Ladar Sensor Strength","description":"Ladar strength."},{"valueFloat":"0","valueInt":null,"displayName":"Magnetometric Sensor Strength","description":"Magnetometric strength."},{"valueFloat":"0","valueInt":null,"displayName":"Gravimetric Sensor Strength","description":"Gravimetric strength."},{"valueFloat":"1140","valueInt":null,"displayName":"Shield Capacity","description":"Amount of maximum shield HP on the item."},{"valueFloat":"1000","valueInt":null,"displayName":"Armor Hitpoints","description":"The number of hit points on the entities armor."},{"valueFloat":"0.4","valueInt":null,"displayName":"Armor EM Damage Resistance","description":"Multiplies EM damage taken by Armor. "},{"valueFloat":"0.9","valueInt":null,"displayName":"Armor Explosive Damage Resistance","description":"Multiplies EXPLOSIVE damage taken by Armor. "},{"valueFloat":"0.75","valueInt":null,"displayName":"Armor Kinetic Damage Resistance","description":"Multiplies KINETIC damage taken by Armor. "},{"valueFloat":"0.65","valueInt":null,"displayName":"Armor Thermal Damage Resistance","description":"Multiplies THERMAL damage taken by Armor. "},{"valueFloat":"1","valueInt":null,"displayName":"Shield EM Damage Resistance","description":"Multiplies EM damage taken by shield"},{"valueFloat":"0.5","valueInt":null,"displayName":"Shield Explosive Damage Resistance","description":"Multiplies EXPLOSIVE damage taken by Armor. "},{"valueFloat":"0.6","valueInt":null,"displayName":"Shield Kinetic Damage Resistance","description":"Multiplies KINETIC damage taken by Armor. "},{"valueFloat":"0.8","valueInt":null,"displayName":"Shield Thermal Damage Resistance","description":"Multiplies THERMAL damage taken by Shield. "},{"valueFloat":"0","valueInt":null,"displayName":"Drone Capacity","description":"This defines the total capacity of drones allowed in the drone bay of the ship"},{"valueFloat":"1","valueInt":null,"displayName":"Tech Level","description":"Tech level of an item"},{"valueFloat":"625000","valueInt":null,"displayName":"Shield recharge time","description":"Amount of time taken to fully recharge the shield."},{"valueFloat":"350","valueInt":null,"displayName":"Capacitor Capacity","description":"Capacitor capacity"},{"valueFloat":"155","valueInt":null,"displayName":"Signature Radius","description":"Signature Radius is used for turret tracking and scanning."},{"valueFloat":"95","valueInt":null,"displayName":"Scan Resolution","description":"The resolution that the vessel can target other objects at."},{"valueFloat":"4.5","valueInt":null,"displayName":"Warp Speed Multiplier","description":""},{"valueFloat":"0","valueInt":null,"displayName":"Meta Level","description":"The ranking of the module within its tech level"},{"valueFloat":"400","valueInt":null,"displayName":"Calibration","description":"Attribute on ships used for ship upgrades"},{"valueFloat":null,"valueInt":"3","displayName":"Rig Slots","description":"The number of rig slots on the ship."},{"valueFloat":null,"valueInt":"3","displayName":"Upgrade Hardpoints","description":"How many upgrades can by fitted to this ship."},{"valueFloat":"0","valueInt":null,"displayName":"Heat Attenuation","description":""},{"valueFloat":"0","valueInt":null,"displayName":"Drone Bandwidth","description":""},{"valueFloat":"1","valueInt":null,"displayName":"Ship Warp Speed","description":"Just for the UI to display the ship warp speed."},{"valueFloat":"2","valueInt":null,"displayName":"Rig Size","description":""},{"valueFloat":"0.1","valueInt":null,"displayName":"Jump Fatigue Multiplier","description":"Multiplier for jump fatigue distance"}]}`

### INVGROUPS

* key (string) - mandatory, LMeve Northbound API Key
* groupID (int) - optional, groupID to show
* categoryID (int) - optional, categoryID to show

**Example output**

`api.php?key=<API-KEY>&endpoint=INVGROUPS&groupID=55`

`[{"groupID":"55","categoryID":"7","groupName":"Projectile Weapon","description":"","iconID":"384","useBasePrice":"0","allowManufacture":"1","allowRecycler":"1","anchored":"0","anchorable":"0","fittableNonSingleton":"0","published":"1"}]`

### INVCATEGORIES

* key (string) - mandatory, LMeve Northbound API Key
* categoryID (int) - optional, categoryID to show

**Example output**

`api.php?key=<API-KEY>&endpoint=INVCATEGORIES&categoryID=6`

`[{"categoryID":"6","categoryName":"Ship","description":"","iconID":null,"published":"1"}]`

### GRAPHICID

* key (string) - mandatory, LMeve Northbound API Key
* typeID (int) - mandatory, typeID of the item

**Example output**

`api.php?key=<API-KEY>&endpoint=GRAPHICID&typeID=653`

`{"typeID":"653","groupID":"28","typeName":"Wreathe","graphicID":"310","description":"Minmatar Industrial Wreathe","graphicFile":"res:\/dx9\/Model\/Ship\/Minmatar\/Industrial\/MI3\/MI3_T1.red","sofFactionName":"minmatarbase","sofHullName":"mi3_t1","sofRaceName":"minmatar"}`

### ALLGRAPHICIDS

Obsolete endpoint - do not use

### GRAPHICIDS

* key (string) - mandatory, LMeve Northbound API Key
* groupID (int) - optional, groupID to show
* categoryID (int) - optional, categoryID to show (categoryID=6 - ships)

**Example output**

`api.php?key=<API-KEY>&endpoint=GRAPHICIDS&groupID=25`

`[{"typeID":"582","groupID":"25","typeName":"Bantam","graphicID":"38","description":"Caldari Frigate Bantam","graphicFile":"res:\/dx9\/model\/ship\/caldari\/Frigate\/CF1\/CF1_T1.red","sofFactionName":"caldaribase","sofHullName":"cf1_t1","sofRaceName":"caldari"},{"typeID":"583","groupID":"25","typeName":"Condor","graphicID":"39","description":"Caldari Frigate Condor","graphicFile":"res:\/dx9\/model\/ship\/caldari\/Frigate\/CF2\/CF2_T1.red","sofFactionName":"caldaribase","sofHullName":"cf2_t1","sofRaceName":"caldari"},{"typeID":"584","groupID":"25","typeName":"Griffin","graphicID":"40","description":"Caldari Frigate Griffin","graphicFile":"res:\/dx9\/model\/ship\/caldari\/Frigate\/CF4\/CF4_T1.red","sofFactionName":"caldaribase","sofHullName":"cf4_t1","sofRaceName":"caldari"}, ... ]`

### MAPREGIONS

* regionID (int) - optional, regionID to show

if no regionID is given, all regions from SDE will be shown

**Example output**

`api.php?key=<API-KEY>&endpoint=MAPREGIONS&regionID=10000068`

`[{"regionID":"10000068","regionName":"Verge Vendor","x":"-2.4249831284325e+17","y":"4.11701036114539e+16","z":"5.15574510559666e+16","xMin":"-2.58065601351461e+17","xMax":"-2.26931024335039e+17","yMin":"3.15825336093158e+16","yMax":"5.0757673613592e+16","zMin":"-6.5212930160258e+16","zMax":"-3.79019719516752e+16","factionID":"500004","radius":"2.2819598585679e+16"}]`