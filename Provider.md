http://supportapi.lenovo.com/Documentation/Provider.html

# Provider

## Service Providers

### Usage

#### URL

*/Version/ServiceProviders*

#### Roles

* WebAPI.REPAIR_STATUS

### Information

This API will return the Service Provider Object
Fields returned are

* Name
* Street
* City
* State
* Phone
* Fax
* Email
* Workinghours
* Coordinates
  * Latitude
  * Longitude
* Brands

### Variants

#### Optional parameters to filter results

**Usage: ?product=ProductID&country=CountryCode&serial=SerialNumber&coordinates=Coordinates**

Same as the parent