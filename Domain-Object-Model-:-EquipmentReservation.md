## EquipmentReservation Object Data Model
```javascript
/**
 * EquipmentReservation ODM.
 * Encapsulates a rental session for equipment and is the date window gear is rented out.
 */
{
    "equipmentReservationId": String,    // Unique ID for the equipment reservation (PK)
    "equipmentId"           : String,   // The equipment which the reservation is for (FK)
    "profileId"             : String,   // The profile who is reserving the equipment (FK)
    "startDate"             : Date,     // The start date for the equipment listing (granularity: YYYY-MM-DD)
    "endDate"               : Date,     // The end date for the equipment listing (granularity: YYYY-MM-DD)
}
```

## EquipmentReservation Example
```javascript
{
    "equipmentReservationId": "df447424-d5a1-11ed-afa1-0242ac120002",
    "equipmentId"           : "00112233-4455-6677-8899-aabbccddeeff",
    "profileId"             : "TjsJyFJIA3p62DWOkLO6OJNi87GYXFFF",
    "startDate"             : 2024-01-12,
    "endDate"               : 2024-01-15,
}
```