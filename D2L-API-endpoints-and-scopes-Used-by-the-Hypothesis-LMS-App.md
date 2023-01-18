The Hypothesis LMS app includes an optional feature set for D2L which allows users to:

- Launch a reading using an specific D2L group category

## API endpoints

D2L admins should know that the Hypothesis LMS app accesses the following D2L API endpoints:


- https://docs.valence.desire2learn.com/res/groups.html#get--d2l-api-lp-(version)-(orgUnitId)-groupcategories-

  Retrieve a list of all the group categories for the provided org unit.

- https://docs.valence.desire2learn.com/res/groups.html#get--d2l-api-lp-(version)-(orgUnitId)-groupcategories-(groupCategoryId)-groups-

  Retrieve a list of all the groups in a particular group category for an org unit.


## API scopes

Based on the list of endpoints above Hypothesis needs OAuth 2.0 keys scoped with:

- `groups:group:read`
- `core:*:*`


