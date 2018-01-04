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
shop: Shop
website
## BarberReview
## ServiceType
## Shop
## StylingService
## User
## UserRole
