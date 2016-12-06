This package follows [Microsoft REST API Guidelines](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md) and thus all the parameters that can be passed to an API call. However, the `fields` parameter is inspired from Facebook Graph API and is not particularly related to the guidelines.

# 1. Data Fetching

There are 3 endpoints that are used to fetch data in this plugin:

## 1.1 Index Request

It is used to fetch a set of records. For example, call to below endpoint will fetch an array of `users`:

`http://api.example.com/users`

## 1.2 Show Request

It is used to fetch a particular record. For example, call to below endpoint will fetch the user with `id` 23:

`http://api.example.com/users/23`

## 1.3 Relations Endpoint

It is used to fetch a set of relations. For example, call to below endpoint will fetch all the comments posted by user with `id` 23.

`http://api.example.com/users/23/comments`

# 2. Parameters

The plugin allows you to modify results of data fetching requests using various parameters, listed below

## 2.1 fields

A comma separated list of fields that are to be returned in results. For example: 
```
http://api.example.com/users?fields=id,name,email,comments{id,text}
```
this will return:
```JSON
{
	"data": [
		{
			"id": 1,
			"name": "John Doe",
			"email": "john@example.com",
			"comments": [
				{
					"id": 1,
					"text": "Lorem ipsum"
				},
				{
					"id": 2,
					"text": "ipsum Lorem"
				}
			]
		},
		{
			"id": 2,
			"name": "Emma Watson",
			"email": "emma@example.com",
			"comments": [
				{
					"id": 5,
					"text": "Lorem ipsum"
				},
				{
					"id": 8,
					"text": "ipsum Lorem"
				}
			]
		}
	],
	"meta": {
		"paging": {
			"links": {
				"next": "http://api.example.com/users?fields=id,name,email&offset=10"
			},
			"total": 2
		},
		"time": 0.036
	}
}
```
### 2.1.1 Model Attributes
For model attributes, you only need to specify their names. In above example, `id`, `name` and `email` are model attributes.

### 2.1.2 Relations
In above example, `comments` is a relation (yes, same as the eloquent relations). For relations, there are more options that can be specified. Consider the following example:

```
http://api.example.com/users?fields=id,name,comments.limit(10).offset(1).order(chronological){id,text}
```

In the above example, you can see various options we can define with a relation:

* **limit** - number of records to return
* **offset** - offset to start fetching results from (for pagination)
* **order** - order in which records should be returned. It can have two values - `chronological` and `reverse_chronological`. Default is `reverse_chronological`
* **list of fields** - curly brackets contains the list of fields to return in the relation objects

#### 2.1.2.1 Relations of Relations

The fields list for a relation cannot contain relations. For example, if `comments` has a relation `user`, then you cannot have `user` in fields list for the relation. You need to specify a new parameter `comments:user` in top fields list.

**Wrong**
```
http://api.example.com/users?fields=id,name,comments{id,text,users}
```

**Correct**
```
http://api.example.com/users?fields=id,name,comments{id,text},comments:user{id,name}
```
### 2.1.3 Default Fields

The `fields` parameter is not compulsory. You can specify a list of default fields in `$default` array of your model. If `fields` parameter is not specified, fields in `$default` will be used. For example,

```PHP
class User extends ApiModel
{
    protected $default = ["id", "name", "email"];
}
```

Now, `http://api.example.com/users` call (not specifying `fields`) will return `id`, `name` and `email`.

## 2.2 filters

A query to filter results. For example:

```
filters=status eq "active" or (status eq "suspended" and deleted_at eq null)
```

Following operations are supported:

Operator             | Description           | Example
-------------------- | --------------------- | -----------------------------------------------------
Comparison Operators |                       |
eq                   | Equal                 | city eq 'Redmond'
ne                   | Not equal             | city ne 'London'
gt                   | Greater than          | price gt 20
ge                   | Greater than or equal | price ge 10
lt                   | Less than             | price lt 20
le                   | Less than or equal    | price le 100
lk                   | Like query in MySql   | name lk "sa%"
Logical Operators    |                       |
and                  | Logical and           | price le 200 and price gt 3.5
or                   | Logical or            | price le 3.5 or price gt 200
not                  | Logical negation      | not price le 3.5
Grouping Operators   |                       |
( )                  | Precedence grouping   | (priority eq 1 or city eq 'Redmond') and price gt 100

**Note**: For security reasons, filters on all fields is not enabled by default. You need to specify a list of filterable fields in `$filterable` array of the model.

## order

An ordering query. For example:

```
order=id,name desc
```

## limit

The number of results to return. If not specified, the **defaultLimit** setting from config is taken (plugin default is 10). This should not exceed the value of **maxLimit** in the config (plugin default is 1000).

## offset

Position to start fetching results from. Used for pagination.