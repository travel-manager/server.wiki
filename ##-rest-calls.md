Our project uses the highest level of rest Hateoas (all benefits described on their [website](https://en.wikipedia.org/wiki/HATEOAS)). All request are structured around a custom HateoasResponse object to store the content and the usable links.
```
{
  content: object,
  links: []
}
```

### URL
All the paths used in this project are structured as follows: `ip`/`object`/`property`

An example based around the User object

| Type of request  | URL | RequestBody | Response |
| ------------- | ------------- | ------------- | ------------- |
| [GET] | `http://travelari.com/api/users/1`  | undefined | User |
| [POST] | `http://travelari.com/api/users` | (JSON) User (without Id) | User |
| [PUT] | `http://travelari.com/api/users` | (JSON) User (with Id) | User |
| [DELETE] | `http://travelari.com/api/users/1` | undefined | Boolean |