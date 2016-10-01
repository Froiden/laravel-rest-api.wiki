You can call relations endpoint to get only the relation and paginate over them. For example, to get a particular user's comments, you can call:

```
GET /api/user/123/comments
```

You can specify which **fields to return, limit, offset and ordering** just like [fields parameter](https://github.com/Froiden/laravel-rest-api/wiki/Fetching-Results#fields). However, you cannot fetch relations. Multi-level relations are not yet supported.