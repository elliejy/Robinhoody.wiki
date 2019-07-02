Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
  * `ProfilePortfolioComponent`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/watchlist/:companyId/edit`
  * `WatchList`
    * `WatchListItem`
* `/companies/:companyId`
  * `CompanyShow`

* `/search`
  * `CompanyIndex`
    * `CompanyIndexItem`