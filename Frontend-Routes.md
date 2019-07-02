Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfilePortfolioComponent`
* `/users/watchlist/:companyId/edit`
  * `WatchList`
    * `WatchListItem`
* `/watchlist/new`
  * `WatchListForm`
* `/companies/:companyId`
  * `CompanyShow`

* `/search`
  * `CompanyIndex`
    * `CompanyIndexItem`