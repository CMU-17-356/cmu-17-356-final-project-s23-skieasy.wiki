## Equipment Object Data Model
```javascript
/**
 * Equipment ODM. 
 * Encapsulates both Ski/Snowboard as they are nearly same for our application purposes.
 */
{
    "equipmentId"         : String,              // Unique ID for equipment rental object (PK)
    "profileId"           : String,              // Profile ID from profile object (FK)
    "title"               : String,              // Title for the equipment
    "description"         : String,              // Description of the equipment
    "price"               : Integer,             // Equipment price/day
    "neighborhood"        : String,              // ENUM value for one of neighborhoods in Pittsburgh where equipment is located
    "equipmentProductName": String,              // Name of the equipment (brand + product name) 
    "bindingsProductName" : String,              // Name of bindings (brand + product name)
    "bootsProductName"    : String,              // Name of the boots (brand + product name)
    "skillLevel"          : String,              // ENUM value (Beginner, Intermediate, Advanced, Expert)
    "equipmentHeight"     : Integer,             // Equipment height (in inches)
    "bootSize"            : Decimal,             // Boot size (in US shoe sizes)
    "wearStatus"          : String,              // ENUM value for the state of the equipment (Factory-New, Minimal-Wear, Field-Tested, Well-Worn, Battle-Scarred)
    "equipmentType"       : String               // ENUM value (ski or snowboard)
    "images"              : [ [String, String] ] // Array of URLs that point to uploaded images of equipment
}
```

## Equipment Example
```javascript
{
    "equipmentId"         : "00112233-4455-6677-8899-aabbccddeeff",
    "profileId"           : "k3nJyFJIA3p62DWOkLO6OJNi87GYXFmP",
    "title"               : "Nordica Enforcers + Gravity Boots Combo",
    "description"         : "Renting out my equipment from last season. The kit comes with a set of male Nordica enforcer skiis, Gravity Boots, and Tyrolia Attack 14 bindings...",
    "price"               : 22.00,                                                                                                                                                     
    "neighborhood"        : "Shadyside",
    "equipmentProductName": "Nordica Enforcer 100",
    "bindingsProductName" : "Tyrolia Attack 14 Gripwalk",
    "bootsProductName"    : "Gravity Boots",
    "skillLevel"          : "Expert",
    "equipmentHeight"     : 68,
    "bootSize"            : 10.5,
    "wearStatus"          : "Minimal-Wear",
    "equipmentType"       : "ski",
    "images"              : [ 
        ["https://DOC-EXAMPLE-BUCKET1.s3.us-west-2.amazonaws.com/skis.png", "PNG"], 
        ["https://DOC-EXAMPLE-BUCKET1.s3.us-west-2.amazonaws.com/bindings.png", "PNG"],
        ["https://DOC-EXAMPLE-BUCKET1.s3.us-west-2.amazonaws.com/boots.png", "PNG"]
    ],
}
```