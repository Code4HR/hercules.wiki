# Catalog
Because HRQLS is an API of APIs it is useful to have a catalog of endpoints, their definitions, and, if applicable, sources and methods of transformation, i.e., where HRQLS gets data and what HRQLS does to data it gets from third parties.

Endpoints are relative to:

[http://hercules.code4hr.org](http://hercules.code4hr.org)

HRQLS is organized into three top level categories: Schools, Safety, and Health, corresponding the top level URLS:
* [`/schools`](https://github.com/Code4HR/hercules/wiki/Catalog#schools)
* [`/crime`](https://github.com/Code4HR/hercules/wiki/Catalog#safety)
* `/?`

## Schools
* [`/schools`](http://hercules.code4hr.org/schools)

Returns an array of (Great Schools rankings for all Hampton Roads cities in Great Schools' database?)

### Example
{

            "gsId": "800",
            "name": "Hampton High School",
            "type": "public",
            "gradeRange": "9-12",
            "enrollment": "1508",
            "gsRating": "2",
            "parentRating": "3",
            "city": "Hampton",
            "state": "VA",
            "districtId": "85",
            "district": "Hampton City Public Schools",
            "districtNCESId": "5101800",
            "address": "1491 W Queen St, \nHampton, VA  23669",
            "phone": "(757) 825-4430",
            "fax": [],
            "website": "http:\/\/hhs.hampton.k12.va.us\/home",
            "ncesId": "510180000742",
            "lat": "37.022846",
            "lon": "-76.38299",
            "overviewLink": "http:\/\/www.greatschools.org\/virginia\/hampton\/800-Hampton-High-School\/?s_cid=gsapi",
            "ratingsLink": "http:\/\/www.greatschools.org\/school\/rating.page?state=VA&id=800&s_cid=gsapi",
            "reviewsLink": "http:\/\/www.greatschools.org\/school\/parentReviews.page?state=VA&id=800&s_cid=gsapi",
            "schoolStatsLink": "http:\/\/www.greatschools.org\/modperl\/achievement\/VA\/800"
        }

Source: [Great Schools API](https://www.greatschools.org/api/registration.page)

## Safety
* `/crime/:City` (generalized example)

Returns for the given City ....

### List of Cities
* [`/crime/Hampton`](http://hercules.code4hr.org/crime/Hampton)

Not implemented:
* `/crime/Chesapeake`
* `/crime/NewportNews`
* `/crime/Norfolk`
* `/crime/Portsmouth`
* `/crime/Suffolk`
* `/crime/VirginiaBeach`

## Health
* `/?`

