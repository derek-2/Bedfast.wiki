   
```js
{
   entities: {
      users: {
         2: {
            id: 2,
            firstName: "derek",            
            lastName: "lee",
            email: "derek@gmail.com"
         },
         47: {
            id: 47,
            firstName: "bob",
            lastName: "the builder",
            email: "builderbob@gmail.com"
         }
      },
      bookings: {
            22: {
               id: 22,
               guestId: 2,
               listingId: 1,
               startDate: 1/11/1111,
               endDate: 1/12/1111
            }
         },
      listings: {
         9000: {
            id: 9000,
            hostId: 47,
            location: "123 street 123",
            availableDays: [1/11/1111,1/12/1111, 1/13/1111,...],
            numGuests: 2,
            numBeds: 2,
            numBaths: 1,
            description: "Great place to stay",
            price: 199         
            }
         },
      reviews: {
         1: {
            id: 1,
            listingId: 9000,
            guestId: 2,
            overallRating: 3,
            body: "it was an okay experience",
            cleanliness: 3,
            accuracy: 3,
            communication: 3,
            location: 3,
            checkIn: 3,
            value: 3
         }
      },
    },
    session: {
        {currentUserId: 2}
      },
     errors: {
        login: ['Invalid username/password combination']
      },
      ui: {
        loading: true/false,
        modal: true/false
      }
}

```