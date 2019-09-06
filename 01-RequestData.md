# Request Data

## Table of Contents
1. [Authentication](#authentication)
2. [Get data via REST API](#get-data-via-rest-api)
3. [Get data via GraphQL](#get-data-via-graphql)
4. [Responses](#responses)


## Authentication

The authenticationis provide with Laravels API authentication.

> There are several ways of passing the API token to your application. [...] You may choose any of these approaches based on the needs of your application.

For more information see the [Laravel documentation](https://laravel.com/docs/6.0/api-authentication#passing-tokens-in-requests).

```bash
# making curl requests with data
-d 'api_token=api_token_123'
```


## Get data via REST API

By default all data will be responsed. If yu want to limit the response to just a few fields you could pass the fields via the query operator.

```bash
# field limitation examples
-d 'fields=id|username|comments.id|comments.content'
-d 'fields=id|username|comments'
-d 'fields=id|username|comments.*'
-d 'fields=*'
```

### Examples
``` bash
# get all users
# GET http://localhost/users
curl "http://localhost/users"

# get user with id
GET http://localhost/users/b6665598-c35c-4b70-bbdb-dc4e14f1a6e9

# get user comments
GET http://localhost/users/b6665598-c35c-4b70-bbdb-dc4e14f1a6e9/comments

# get user comment with id
GET http://localhost/users/b6665598-c35c-4b70-bbdb-dc4e14f1a6e9/comments/0a8b39e3-4bcb-442d-8543-94bd2d46a381
```


## Get data via GraphQL

For GraphQL support you need to add `Content-Type: application/graphql` to the headers.

To request data via GraphQL there are two posibile ways.

```bash
# Request via GraphQL Query
{
    users {
        id,
        comments {
            id,
            content
        },
        username
    }
}

# Request via JSON
{ "query": "{\r\n\tusers {\r\n\t\tid,\r\n\t\tcomments {\r\n\t\t\tid,\r\n\t\t\tcontent\r\n\t\t},\r\n\t\tusername\r\n\t}\r\n}" }
```

### Examples

The following examples will be sent as GraphQL Queries.

```bash
# get all users
POST http://localhost
{
    users {
        id,
        comments {
            id,
            content
        },
        username
    }
}

# get user with id
POST http://localhost
{
    user (id: "b6665598-c35c-4b70-bbdb-dc4e14f1a6e9") {
        id,
        comments {
            id,
            content
        },
        username
    }
}

# get user comments
POST http://localhost/users/b6665598-c35c-4b70-bbdb-dc4e14f1a6e9
{
    comments {
        id,
        content
    }
}

# get user comment with id
POST http://localhost/users/b6665598-c35c-4b70-bbdb-dc4e14f1a6e9
{
    comment (id: "0a8b39e3-4bcb-442d-8543-94bd2d46a381") {
        id,
        content
    }
}
```

## Responses

By default, the response data will be json.
The supported response types are JSON and XML. To set one response type add `Accept: application/json` or `Accept: application/xml` to the headers.

### Examples

```bash
# REST: JSON
curl "http://localhost/users"

# REST: XML
curl -H "Accept: application/xml" "http://localhost/users"

# GraphQL: JSON
curl -H "Content-Type: application/graphql" -X POST "http://localhost/users"

# GraphQL: XML
curl -H "Accept: application/xml" -H "Content-Type: application/graphql" -X POST "http://localhost/users"
```
