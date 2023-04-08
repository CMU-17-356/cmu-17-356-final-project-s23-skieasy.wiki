## User Object Data Model
```javascript
{
    "userId"      : String,    // User ID derived from OAuth account (PK)
    "neighborhood": String,    // ENUM value for one of neighborhoods in Pittsburgh
    "height"      : Integer,   // Rider height (in inches)
    "gender"      : String,    // ENUM value for a gender (M, F, N)
    "bootSize"    : Decimal,   // Rider boot size (in US shoe sizes)
    "skiBoolean"  : Boolean,   // Boolean value if Rider is a skier
    "boardBoolean": Boolean,   // Boolean value if Rider is a snowboarder
}
```

## User Example
```javascript
{
    "userId"      : "k3nJyFJIA3p62DWOkLO6OJNi87GYXFmP",
    "neighborhood": "Shadyside",
    "height"      : 70,
    "gender"      : "M",
    "bootSize"    : 10.5,
    "skiBoolean"  : true,
    "boardBoolean": false,
}
```