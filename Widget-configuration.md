Conf needs to be like the following:
```json
{
  "whatever": "whatever",
  "foo": "bar",
  "data": {
    "route": "/auth/{test}/{api-key}",
    "method" : "get",
    "username": "foo",
    "password": "bar"
  }
}
```
- "data" is always needed
- {test} is to replace when the conf is created
- {api-key} will always be replaced by the API with the API key corresponding to the provider of the widget
- "route" is always needed
- "method" is always needed, possible values are get or post
- if "method" or "route" are not present, the conf is not valid
- the rest of the data section, apart "route" and "method" will be used as a form if post method is specified, else it will be ignored
- "token" is not always needed, if specified it will pass the value of the field in the authorization header field.