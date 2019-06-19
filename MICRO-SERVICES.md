

## User-Service(Uses Mysql) + JWT
   
   ###  Fields it contains
* Name
* Mobile number
* Email-Id
* Password
* Aadhar number




## Booking-Service(uses Mysql & KAFKA (i.e producer))
   ### Fields it contain  are as follows:
   * UUID
   * Mail-Id(of User)
   * Mail-Id(of storage-owner)
   * Location
   * Area
   * Partition-Number
   * Start-Date
   * End-Date 


## User_Management Service(Using mongo)
### Mail-id(using this we can fetch information)
#### Listed Storage Units
  1. Location
  2. sq.ft
  3. status
  4. UUID

#### Booked Storage Units
   1. UUId
   2. Mail-Id(owner)
   3. Name
   4. Location
   5. Sq.ft
   6. Days/months left


## Warehouse-Service(uses Mongo-DB)
  fields it contain as follows:
   * Image
   * Maild-Id(of owner)
   * UUID(warehouse)
   * Location
   * Number of partitions

   Individual-Partition:

   * Number(1 to n)
   * Refrigerator / not
   * Status
   * Size
   * Cost
   * Tenant-Information
      * Name
      * Mail-Id
      * Mobile
      * Start-Date
      * End-Date
    
