## EquipmentImages Object Data Model
```javascript
{
    "imageId"     : String,    // Image ID derived from image object (PK)
    "image"       : File,      // Image of equipment
    "content_type": String,    // Content type of image file
    "equipmentId" : Integer,   // EquipmentId derived from equipment object (FK)
}
```

## EquipmentImages Example
```javascript
{
    "imageId"      : "k3nJyFJIA3p62DWOkLO6OJNi87GYXFmP",
    "image"        : "icon.png",      
    "content_type" : "PNG",  
    "equipmentId"  : "kf9ijfuFU84jf7jfy3DFsfr8jh3jg",   

}
```