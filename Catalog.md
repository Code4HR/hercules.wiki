# Catalog
Because HRQLS is an API of APIs it is useful to have a catalog of endpoints, their definitions, and, if applicable, sources and methods of transformation, i.e., where HRQLS gets data and what HRQLS does to data it gets from third parties.

HRQLS is organized into three top level categories: Schools, Safety, and Health, corresponding the top level URLS:
* `/schools`
* `/crime`
* `/?`

## Schools
* `/schools`

Returns ...

Source: [Great Schools API](https://www.greatschools.org/api/registration.page)

## Safety
* `/crime/:City` (generalized example)

Returns for the given City ....

### List of Cities
* `/crime/Hampton`

Not implemented:
* `/crime/Chesapeake`
* `/crime/NewportNews`
* `/crime/Norfolk`
* `/crime/Portsmouth`
* `/crime/Suffolk`
* `/crime/VirginiaBeach`

## Health
* `/?`

