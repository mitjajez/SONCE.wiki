### Table of Contents

1. [Circuits](#circuits)
1. [Elements](#elements)
1. [Links](#links)
1. [Subscriptions](#subscriptions)
1. [Components](#components)
1. [Symbols](#symbols)

# Working Databases Shema

## Circuits

```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "name": "general",                       // String           Circuit Name
  "type": "standalone",                    // String           Circuit Type: standalone, component
  "created": new Date(1432937851208),      // Date             Creation Timestamp
  "modified": new Date(1432937851208),     // Date             Modified Timestamp
  "elements": 123,                         // Integer          Elements Counter
  "members": [                             // Array(String)    Circuit Members
      "username1",                         // String           User Username
      "username2",
      "username3"
  ],
  "moderators": [                          // Array(String)    Circuit Moderators
      "username1",                         // String           User Username
      "username2"
  ],
  "owner": {                               // Object           Circuit Owner User
    "_id": "CABrXSHpDqbZXGkYR",            // Random.id()      User Id
    "username": "john"                     // String           User Username
  },
}
```

#### Fields

| Fields          | Type               | Description                                                        |
| :-------------- | :----------------- | :----------------------------------------------------------------- |
| _id             | Random.id()        | Circuit Id                                                         |
| name            | String             | Circuit Name                                                       |
| type            | String             | Circuit Type                                                       |
| created         | Date               | Creation Timestamp                                                 |
| modified        | Date               | Last Change Timestamp                                              |
| elements        | Integer            | Elements Counter                                                   |
| members         | Array[String]      | Circuit Users                                                      |
| members.0       | String             | User Members                                                       |
| moderators      | Array[String]      | Circuit Moderators                                                 |
| moderators.0    | String             | User Username                                                      |
| owner           | Object             | Owner User                                                         |
| owner._id       | Random.id()        | User Id                                                            |
| owner.username  | String             | User Username                                                      |

#### Indexes

| Fields          | Options            |
| :-------------- | :----------------- |
| name            | unique, sparce     |
| owner._id       |                    |

## Elements

```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "name": "R2",                            // String           Element Name
  "value": "10k",                          // String           Element Value
                                           // (numbers with case sensitive characters)
                                           // (p-piko, n-nano, u-micro, m-mili, k-kilo, M-mega, G-giga)
  "component": "r",                        // String           Component Key
  "type": "ntc",                           // String           Element Type
  "symbol": "r-ntc"                        // String           Symbol name
  "cid": "25fkmHMDeFp57ZqYg",              // Random.id()      Circuit Id
  "pins": [                                // Array(String)    Symbol Pins
    {
      "key": "C",                          // String           Pin Id
      "x":0,                               // Number           Pin dX position
      "y":-30                              // Number           Pin dY position
      "net": "n3",                         // String           Net name that pin is connected to
    },
  ],
  "transform": {                           // Object           Element position
    "x": "12",                             // String           translateX
    "y": "34",                             // String           translateY
    "rot": "0"                             // String           rotateZ
  },
  "model": {
    "name": "r",                           // String           Simulation model name
    "options": {}                          // Object(String)   Simulation model options
  },
  "mentions": [                            // Array(String)    Mentioned Usernames
    "username1"
  ],
  "added": new Date(1432937851208),        // Date             Element Addon Timestamp
  "modified": new Date(1432937851208),     // Date             Modification Timestamp
}
```
#### Fields

| Fields          | Type               | Description                                                        |
| :-------------- | :----------------- | :----------------------------------------------------------------- |
| _id             | Random.id()        | Element Id                                                         |
| name            | String             | Element Name                                                       |
| value           | String, RegEx      | Element Value                                                      |
| component       | String             | Component Key                                                      |
| type            | String             | Element Type                                                       |
| symbol          | String             | Symbol Name                                                        |
| cid             | Random.id()        | Circuit Id                                                         |
| pins            | Array[Object]      | Component Pins                                                     |
| pins.key        | String             | Pin Key                                                            |
| pins.x          | Number             | Pin position x                                                     |
| pins.y          | Number             | Pin position y                                                     |
| pins.net        | String             | Net name that pin is connected to                                  |
| transform       | Array[String]      | Element position                                                   |
| transform.x     | String             | translateX                                                         |
| transform.y     | String             | translateY                                                         |
| transform.rot   | String             | rotateZ                                                            |
| model           | Object             |                                                                    |
| model.name      | String             | Simulation model name                                              |
| model.options   | Object             | Simulation model options                                           |
| mentions        | Array[String]      | Mentioned Usernames                                                |
| added           | Date               | Element Addon Timestamp                                            |
| modified        | Date               | Modification Timestamp                                             |


#### Indexes

| Fields          | Options            |
| :-------------- | :----------------- |
| cid, added      |                    |

## Links

```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "name": "w3",                            // String           Linke Name
  "d": "M100 100 V 300 H 300",             // String           Linke data
  "type": "gnd",                           // String           Linke Type ("Power", ..)
  "ends": [                                // Array(Object)
    {
      "e":R2,                              // String           Element name that link is connected to
      "p":p                                // String           Pin id of Element that link is connected to
    },
  ],
  "added": new Date(1432937851208),        // Date             Linke Addon Timestamp
  "modified": new Date(1432937851208),     // Date             Modification Timestamp
  "cid": "25fkmHMDeFp57ZqYg",              // Random.id()      Circuit Id
  "mentions": [                            // Array(String)    Mentioned Usernames
    "username1",
  ],
}
```
#### Fields

| Fields          | Type               | Description                                                        |
| :-------------- | :----------------- | :----------------------------------------------------------------- |
| _id             | Random.id()        | Linke Id                                                            |
| name            | String             | Linke Name                                                          |
| d               | String             | Linke Data                                                          |
| type            | String             | Linke Type                                                          |
| ends            | Array[Object]      | Connected Element Pins                                             |
| ends.e          | String             | Element name that link is connected to                             |
| ends.p          | String             | Pin id of Element that link is connected to                        |
| added           | Date               | Link Addon Timestamp                                               |
| modified        | Date               | Modification Timestamp                                             |
| cid             | Random.id()        | Circuit Id                                                         |
| mentions        | Array[String]      | Mentioned Usernames       |


#### Indexes

| Fields          | Options            |
| :-------------- | :----------------- |
| cid, added      |                    |

## Subscriptions

```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "name": "my-cool-projects",              // String           Subscription Name
  "created": new Date(1432937851208),      // Date             Subscription Creation Timestamp
  "lastseen": new Date(1432937851208),     // Date             Last Seen Timestamp
  "cid": "25fkmHMDeFp57ZqYg",              // Random.id()      Circuit Id
  "f": true,                               // Boolean          Favorited
  "open": true,                            // Boolean          Is Circuit Opened
  "alert": true,                           // Boolean          Circuit has unviewed changes for this user
  "unread": 5,                             // Number           Counter of unread changes with mentions
  "archived": false,                       // Boolean          Archived
  "user": {                                // Object           User
    "_id": "CABrXSHpDqbZXGkYR",            // Random.id()      User Id
    "username": "liam",                    // String           User Username
  },
}
```

#### Fields

| Fields          | Type               | Description                                                        |
| :-------------- | :----------------- | :----------------------------------------------------------------- |
| _id             | Random.id()        | Subscriptions Id                                                   |
| name            | String             | Subscription Name                                                  |
| created         | Date               | Subscription Creation Timestamp                                    |
| lastseen        | Date               | Last Seen Timestamp                                                |
| cid             | Random.id()        | Circuit Id                                                         |
| f               | Boolean            | Favorited                                                          |
| open            | Boolean            | Is Circuit Opened                                                  |
| alert           | Boolean            | Circuit has unread changes/messages for this user                  |
| unread          | Number             | Counter of unread changes/messages with mentions                   |
| archived        | Boolean            | Archived                                                           |
| user            | Object             | User                                                               |
| user._id        | Random.id()        | User Id                                                            |
| user.username   | String             | User Username                                                      |

#### Indexes

| Fields          | Options            |
| :-------------- | :----------------- |
| cid, u._id      | unique             |
| name            | unique             |
| open            |                    |
| alert           |                    |
| unread          |                    |

# Library Databases Schemas

## Components
```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "key": "d-rectifier"                     // String
  "name": "Diode rectifier",               // String           Component Name
  "types": [                               // Array(String)    Component Types
    "rectifier",                           // String           Component Type
    "zener",                               // String           Component Type
    "schottky"                             // String           Component Type
  ],
  "category": "semiconductors",            // String           Component Category
  "tags": [                                // Array(String)    Component Tags
    "pasive",                              // String           Component Tag
  ],
  "sim": {                                 // Object           Component Simulation
    "key": "d",                            // String           Simulation Key
    "model": "pn"                          // String           Simulation Model
  },
  "footprints": [                          // Array(String)    Component Footprints TODO: This is for PCB packet
    ""                                     // String           Simulation Model
  ]
}
```

#### Fields

| Fields          | Type               | Description                                                        |
| :-------------- | :----------------- | :----------------------------------------------------------------- |
| _id             | Random.id()        | Component Id                                                       |
| key             | String             | Component Key                                                      |
| name            | String             | Component Name                                                     |
| types           | Array(String)      | Component Types                                                    |
| types.0         | String             | Component Type                                                     |
| category        | String             | Component Category                                                 |
| tags            | Array(String)      | Component Types                                                    |
| tags.0          | String             | Component Type                                                     |
| sim             | Object             | Component Simulation                                               |
| sim.key         | String             | Simulation Key                                                     |
| sim.model       | String             | Simulation Model                                                   |

#### Indexes

| Fields          | Options            |
| :-------------- | :----------------- |
| _id             | unique             |
| key             | unique             |
| name            | unique             |
| category        |                    |

## Symbols
```js
{
  "_id": "22nytdn4QqKvSk2Av",              // Random.id()
  "key": "d-rectifier"                     // String           Symbol Key
  "title": "Rectifier diode",              // String           Symbol Title
  "unit": "mm",                            // String           Symbol measure unit
  "svg": "d-rectifier-iec-eu-mm",          // String           Symbol SVG definition name
  "pins": [                                // Array(String)    Symbol Pins
    {
      "key": "C",                          // String           Pin Id
      "x":0,                               // Number           Pin dX position
      "y":-30                              // Number           Pin dY position
    },
    {
      "key": "A",                          // String           Pin Id
      "x":0,                               // Number           Pin dX position
      "y":30                               // Number           Pin dY position
    },
    ...    
  ]
}
```

#### Fields

| Fields          | Type               | Description                                                        |
| :-------------- | :----------------- | :----------------------------------------------------------------- |
| _id             | Random.id()        | Symbol Id                                                          |
| key             | String             | Symbol Key                                                         |
| title           | String             | Symbol Name                                                        |
| unit            | String             | Symbol unit                                                        |
| svg             | String             | Library SVG definition id                                          |
| pins            | Array(String)      | Component Pins                                                     |
| pins.key        | String             | Pin Key                                                            |
| pins.x          | Number             | Pin position x                                                     |
| pins.y          | Number             | Pin position y                                                     |

#### Indexes

| Fields          | Options            |
| :-------------- | :----------------- |
| cid, added      |                    |
