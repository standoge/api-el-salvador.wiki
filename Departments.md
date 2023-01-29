This endpoint return data about El Salvador departments. It connects with DB to extract the `depname` attribute. Using the `ORM` make relationships to also return municipalities within department and the zone that belongs.

## Departments
To get information about departments, just use `/departments/<name>` endpoint where `<name>` is the name of the department you would like to know about.

## Resources
To get images or zip-codes of municipalities in a department use:
* `/scraper/zipcodes/<name>` for zip-codes. 
* `/scraper/images/departments/<name>` for images.