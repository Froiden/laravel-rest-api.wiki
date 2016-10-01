This package follows Microsoft Rest API Guidelines, except `fields` parameter, which is inspired from Facebook Graph API.

# Parameters

## fields

A comma separated list of fields that are to be returned in results. For example: 
```
fields=id,name,email,comments
```

The fields in this can be of two types:
* **Model Attributes** - `id`, `name` and `email` are attributes
* **Relations** - `comments` is a relation (yes, same as the eloquent relations)

For model attributes, you simply need to specify names. For relations, there are more options.

### Relations Options

Consider the following example:

```
fields=id,name,comments.limit(10).offset(1).order(chronological){id,text}
```

In the above example, you can see various options we can define with a relation:

* **limit** - number of records to return
* **offset** - offset to start fetching results from (for pagination)
* **order** - order in which records should be returned. It can have two values - `chronological` and `reverse_chronological`. Default is `reverse_chronological`
* **list of fields** - curly brackets contains the list of fields to return in the relation objects

***

**Note**: The fields list for a relation cannot contain relations. For example, if `comments` have a relation `user`, then you cannot have `user` in fields list for the relation. You need to specify a new parameter `comments:user` in top fields list:

```
fields=id,name,comments{id,text},comments:user{id,name}
```

***

**Note**: If you do not specify `fields` parameter, the list of fields given in `$default` array of the model will be used. It contains only id field by default.

```PHP
class User extends ApiModel
{
    protected $default = ["id", "name", "email"];
}
```