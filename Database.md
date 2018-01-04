![](https://s3.amazonaws.com/barberharbor-artwork/ERD.png)
# Model
(all beans possess an id field of type Long)
## Appointment:
* customer: User
* barber: Barber
* time: String
* stylingService: StylingService
* appointmentStatus: AppointmentStatus
## AppointmentStatus
* status: String 
##  Artwork
* barber: Barber
* picturePath: String
## ArtworkComment
* artwork: Artwork
* comment: String
* user: User
## Barber extends User
* shop: Shop
* website: String
* profilePicture: String
## BarberReview:
* barber: Barber
* rating: double
* comment: String
## ServiceType
* type: String
## Shop
* name: String
* latitude: double
* longitude: double
* phone: String
* website: String
* address: String
* description: String
* openingTime: String
* closingTime: String
## StylingService
This class acts as a junction between a barber a particular ServiceType(Hair Cut, Waxing, Beard trim, etc.), a unique description for the barber to express themselves, and a specific price.

* description: String
* price: double
* barber: Barber
* type: ServiceType
## User
* username: String
* password: String
* fname: String
* lname: String
* email: String
* role: UserRole
## UserRole
User or Barber

* role: String