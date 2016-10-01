Errors returned by the API are JSON responses in following form:

```JSON
{
   "error": {
       "code": 422,
       "message": "Request could not be validated",
       "details": [
           //
       ],
       "innererror": {
             "code": 1001
       }
   }
}
```




