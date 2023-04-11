## Profile Object Data Model
```javascript
{
    "userId"      : String,    // User ID derived from OAuth account (FK)
    "profileId"   : String,    // Profile ID from profile object (PK)
    "neighborhood": String,    // ENUM value for one of neighborhoods in Pittsburgh
    "height"      : Integer,   // Rider height (in inches)
    "gender"      : String,    // ENUM value for a gender (M, F, N)
    "bootSize"    : Decimal,   // Rider boot size (in US shoe sizes)
    "userType"    : String     // ENUM value (ski or snowboard)
}
```

## Profile Example
```javascript
{
    "userId"      : "k3nJyFJIA3p62DWOkLO6OJNi87GYXFmP",
    "profileID"   : "jf8ffj3bcs639nffjsg4ynfi8XHF7hhf",
    "neighborhood": "Shadyside",
    "height"      : 70,
    "gender"      : "M",
    "bootSize"    : 10.5,
    "userType"    : "ski"

}
```