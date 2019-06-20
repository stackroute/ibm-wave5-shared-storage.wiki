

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


## User-profile Service(Using mongo)
### Mail-id(using this we can fetch information)
#### Listed Storage Units
  1. Location
  2. name
  4. Occupied partitions
  5. total partitions
6. UUID


#### Booked Storage Units
   1. UUId
   2. Mail-Id(owner)
   3. Name
   4. Location
   5. Sq.ft
   6. Days/months left


## Warehouse-Service(uses Mongo-DB)
 ```
{
    name: "",
    image_url: ",
    emailId_owner: "",
    uuid: "",
    time_stamp: "",
    no_of_partitions: "",
    partitions: [
        {
            uuid: "",
            type: "",
            size: "",
            cost: "",
            tenant_info: {
                name: "",
                email_id: "",
                mobile_no: "",
                start_date: "",
                end_date: ""
            }
        }
    ],
    location: "area",
    address: "exact address",
    occupied_partitions: ""
    total_capacity:""
   }
```


## Listed Storage Unit (Owner)
 ```
{
   
    emailId: "",
    listed storage unit: [
        {   name: "",
            uuid: "",
            location: "",
            occupied_partition: "",
            total_partition: "",

   } ]
```



## Booked Storage Unit (Client)
 ```
{
   
    emailId: "",
    booked storage unit: [
        {   name: "",
            uuid: "",
            location: "",
            sqft: "",
            start_date: "",
            end_date: ""

   } ]
```