Endpoint to get information about a municipality. It will return:
* Department to which it belongs
* Iso-code
* Zone name
## Endpoint:
```
/municipalities/<name>?department=<d_name>
```
`<name>` is the name of department you would like to know about.

`<d_name>` can be specified for a municipality in a specific department, as some municipalities' names are repeated throughout the country. This is optional and, by default, will return whole matches.
