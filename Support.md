http://supportapi.lenovo.com/Documentation/Support.html

Support

Service Requests

Usage

URL

/Version/ServiceRequests/ServiceRequestId/SerialNumber
Roles

WebAPI.REPAIR_STATUS
Information

This API will return the Service Request Object
Fields returned are

SrNumber
Name
Status
Created
Orders
ID
Type
Status
Created
MDSField
Steps
ID
Title
Detail
Created
Variants

Service ID not passed in query string

Usage: /ServiceRequest/SerialNumber
Same as the parent
Service Orders

Usage

URL

/Version/ServiceOrders/SerialNumber
Roles

WebAPI.REPAIR_STATUS
Information

This API will return the Service Order Object
Fields returned are

ID
Title
Status
Created
Steps
ID
Title
Detail
Created