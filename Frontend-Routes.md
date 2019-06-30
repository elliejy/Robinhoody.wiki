Our components are organized as follows:

* <code>Root</code>
  * <code>App</code>
    * <code>NavBar
    * (main component goes here)
    * <code>Footer</code>

The following routes, defined in App, will render components between NavBar and Footer.
* <code>/</code>
* <code>/login</code>
  * <code>SessionForm</code>
* <code>/signup</code>
  * <code>SessionForm</code>
* <code>/users/:userId</code>
  * <code>ProfilePortfolioComponent</code>
* <code>/users/watchlist/:companyId/edit</code>
  * <code>WatchList</code>
    * <code>WatchListItem</code>
* <code>/watchlist/new</code>
  * <code>WatchListForm</code>
* <code>/companies/:companyId</code>
  * <code>CompanyShow</code>

* /search
  * <code>CompanyIndex</code>
    * <code>CompanyIndexItem</code>