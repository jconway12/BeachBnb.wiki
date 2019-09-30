```js
{
  entities: {
     locations: {
        1: {
          id: 1
          city: 'Buenos Aires'
          country: 'Argentina'
          lat: 34.6037
          lon: 58.3816
          bnb_ids: [1]
        }
        2: {
          id: 1
          city: 'Boston'
          country: 'United States'
          lat: 42.3601
          lon: 71.0589
          bnb_ids: [2]
        }
     }
     bnbs: {
        1: {
          id: 1
          title: 'Modern Apartment in Downtown BA'
          description: 'Clean, with good location'
          location_id: 1
          owner_id: 2
          reservation_ids: []
        }
        2: {
          id: 1
          title: '4 bedroom townhouse'
          description: 'easy access to public transportation'
          location_id: 2
          owner_id: 1
          reservation_ids: [1]
        }
     }
     users: {
        1: {
          id: 1
          first_name: Mark
          last_name: Wallberg
          email: mark@hotmail.com
        }
        2: {
          id: 2
          first_name: Ricardo
          last_name: Darin
          email: Ricardo@aol.com
        }
     }
     reviews: {
        1: {
          id: 1
          title: 'nice stay'
          body: 'great place in downtown BA'
          author_id: 1
          reviewable_id: 1
          reviewable_type: bnb      
        }
     }
     reservations: {
        1: {
          id: 1
          start_date: 12/20/2019
          end_date: 01/01/2020
          renter_id: 2
          bnb_id: 2 
        }
     }
  }
  errors: { login: ["Incorrect username and or password"] }
  ui: { loading: true/false }
}
```