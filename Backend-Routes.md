Home Page
- GET /StaticPagesController#root

# Users
- ``GET`` ``/api/users/:id`` - returns information for a specific user, including their bookings and listings
- ``POST`` ``/api/users`` - sign up page
- ``PATCH`` ``/api/users/:id`` - edit user credentials
- ``DELETE`` ``/api/users/:id`` - delete user account

# Sessions
- ``POST`` ``/api/session`` - login user
- ``DELETE`` ``/api/session`` - logout user

# Bookings
- ``POST`` ``/api/bookings/`` - register a booking
- ``DELETE`` ``/api/bookings/:id`` - remove a booking
- ``PATCH`` ``/api/bookings/:id`` - update booking
- ``GET`` ``/api/bookings/:id`` - returns a specific booking

# Listings
- ``GET`` ``/api/listings`` - returns all listings
- ``POST`` ``/api/listings`` - add new listing
- ``DELETE`` ``/api/listings/:id`` - remove a listing
- ``PATCH`` ``/api/listings/:id`` - update an existing listing
- `GET` `/api/listings/:searchTerm` - returns all listings that have the keyword search term
- `GET` `/api/listings/:startDate` - returns listings that are available on this date
- `GET` `/api/listings/:startDate/:endDate` - returns listings that are available from a specific time frame
- `GET` `/api/listings/:numGuests` - returns all listings that can support numGuests