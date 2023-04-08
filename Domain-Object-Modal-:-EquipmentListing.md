## EquipmentListing Object Data Model
```javascript
/**
 * EquipmentListing ODM.
 * Encapsulates a user listing for equipment and is the date windows gear is available.
 */
{
    "equipmentListingId": String,   // Unique ID for the equipment listing (PK)
    "equipmentId"       : String,   // The equipment which the listing window is for (FK)
    "profileId"         : String,   // The profile that created the listing (FK)
    "startDate"         : Date,     // The start date for the equipment listing (granularity: YYYY-MM-DD)
    "endDate"           : Date,     // The end date for the equipment listing (granularity: YYYY-MM-DD)
}
```

## EquipmentListing Example
```javascript
{
    "equipmentListingId": "dab8c770-d5a1-11ed-afa1-0242ac120002"
    "equipmentId"       : "00112233-4455-6677-8899-aabbccddeeff",
    "profileId"           : "k3nJyFJIA3p62DWOkLO6OJNi87GYXFmP",
    "startDate"         : 2024-01-10,
    "endDate"           : 2024-03-05,
}
```