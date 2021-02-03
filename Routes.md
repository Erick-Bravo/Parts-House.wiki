# Routes

### (Get)
 - Splash Page (/)
 - User Parts House (/user/:userId/parts-house/:partsHouseId) 
 - Appliances (/user/:userId/parts-house/:partsHouseId/locations/:locationId/appliances)
 - Electronics (/user/:userId/parts-house/:partsHouseId/locations/:locationId/electronics)
 - Other (/user/:userId/parts-house/:partsHouseId/locations/:locationId/other)
  
 ### (POST/DELETE)
 - Create "location" (/user/:userId/parts-house/:partsHouseId/locations/create)
 - Delete "location" (/user/:userId/parts-house/:partsHouseId/locations/:locationId/delete)
 
 - Create "Record" (/user/:userId/parts-house/:partsHouseId/locations/:locationId/records/create)
 - Delete "Record" (/user/:userId/parts-house/:partsHouseId/locations/:locationId/records/:recordsId/delete)
 
 - Create "Part" (/user/:userId/parts-house/:partsHouseId/locations/:locationId/records/:recordsId/parts/create)
 - Delete "Part" (/user/:userId/parts-house/:partsHouseId/locations/:locationId/records/:recordsId/parts/:partsId/delete)
