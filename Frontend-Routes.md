Component organization:
* Root
  * App
    * NavBar
    * Main Components
    * Footer

The following routes, defined in App, will render components between NavBar and Footer:
* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /destinations
  * LocationsIndex
    * LocationDetail
     * BnbsIndex
       * BnbDetail
         * BnbReservationForm
         * ReviewIndex
* /destinations/locations/:locationId
  * LocationDetail
* /destinations/locations/:locationId/bnbs/:bnbId
  * BnbDetail
* /destinations/locations/:locationId/bnbs/:bnbId/reservations/new
  * BnbReservationForm
* /destinations/locations/:locationId/bnbs/:bnbId/reservations/:reservationId/edit
  * BnbReservationForm
* /destinations/locations/:locationId/bnbs/:bnbId/reviews/new
  * ReviewForm
* /profile
  * UserDetail
  * ReservationIndex
    * ReservationDetail
  * ReviewIndex
* /profile/reservations/:reservationId
  * ReservationDetail
* /profile/reservations/:reservationId/edit
  * BnbReservationForm
* /profile/bnbs
  * BnbsIndex
* /profile/bnbs/:bnbId
  * BnbDetail
* /profile/bnbs/new
  * NewBnbForm
* /profile/reviews/new
  * ReviewForm
* /profile/bnbs/:bnbId/edit 
  * NewBnbForm


