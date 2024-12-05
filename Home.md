# Welcome to the rental-residences-hub wiki!

This web application is clone of AirBnb. Its features:

## Features

1. Review existing rentals properties
2. Read only reviews and photos
3. Signed up users are able to:
* 3.1 create their spots for rent with photos and detailed information.
* 3.2 read, create, update and remove reviews with photos;
* 3.3 owner of a property is able to manage it: create, update and delete.

## Database Schema Design

![airbnb-database-schema]

[airbnb-database-schema]: https://appacademy-open-assets.s3.us-west-1.amazonaws.com/Modular-Curriculum/content/week-12/airbnb-db-schema.png
[airbnb-db-diagram-info]: https://appacademy-open-assets.s3.us-west-1.amazonaws.com/Modular-Curriculum/content/week-12/airbnb-db-diagram-info.txt


## Redux state pseudocode

1. When app is loaded check for current user
* 1.2 If the user is not logged in then load all available spots
* 1.3 If the user logged in load its spots, bookings and reviews
