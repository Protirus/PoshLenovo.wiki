http://supportapi.lenovo.com/Documentation/Contact.html

# Contacts

## Support Contacts

### Usage

#### URL

_/Version/SupportContacts_

#### Roles

* WebAPI.REPAIR_STATUS

### Information

This API will return the Support Contacts Object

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