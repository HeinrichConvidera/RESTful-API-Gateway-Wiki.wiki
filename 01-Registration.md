# Registration

This chapter deals with the subject of registration and how to offer your APIs.

## Table of Contents

1. [API Definition](#api-definition)
1. [Register API](#register-api)
1. [Change resource names](#change-resource-names)
1. [Resource whitelist blacklist](#resource-whitelist-blacklist)
1. [List all your APIs](#list-all-your-apis)
1. [Show API](#show-api)
1. [Update API](#update-api)
1. [Delete API](#delete-api)
1. [API Evaluation](#api-evaluation)
1. [Gateway Open API Definition](#gateway-open-api-definition)


## API Definition

To register an API the system requieres an OpenAPI specification v3 of your API.

> **OpenAPI Specification** (formerly Swagger Specification) is an API description format for REST APIs. An OpenAPI file allows you to describe your entire API.

For more information about OpenAPI visit there [homepage](https://swagger.io/docs/specification/about/) or look to the decisions of the [implementation chapter](./05-Implementation#openapi).


## Register API

The registration of you API is simple. Just send your OpenAPI definition to the system. You can pass the OpenAPI definition via file, text or url.

```bash
# system url
url="http://localhost/gateway/api?api_token=<api-token>"

# option a) OpenAPI definition via url
data='{
    "url": "<url-to-openapi-yaml>"
}'
# option b) OpenAPI definition via text
data='{
    "definition": "<openapi-yaml-as-string>"
}'
# option c) OpenAPI definition via file
data='{
    "file": "<file-upload-with-openapi-yaml>"
}'

# send request
curl -d "'"${data}"'" -H "Content-Type: application/json" -X POST "${url}"
```

> **Note:** The Response is the saved API resource with its ID.

Note: REST resources should always be plural. But may REST API in this world ignore this rule. To match the resource user and users together and fix the singular form each resource name will be tried to pluralize.

## Change resource names

If you are using non standard resource names you have the change to change them when you register the API.

```bash
url="http://localhost/gateway/api?api_token=<api-token>"
data='{
    "url": "<url-to-openapi-yaml>",
    "dictionary": {
		"Benutzer": "users",
		"Kommentare": "comments"
	}
}'
curl -d "'"${data}"'" -H "Content-Type: application/json" -X POST "${url}"
```

> **Note:** Resource will by default tried to be pluralized.  
> `/user -> /users`

## Resource whitelist blacklist

To restrict your offert resources you can you a whitelist or blacklist.

With include you especially define which resources you only offers and with exclude you define which resources from the OpenAPI definition you especially exclude from your offer.

```bash
# whitelist with include
url="http://localhost/gateway/api?api_token=<api-token>"
data='{
    "url": "<url-to-openapi-yaml>",
    "include": [
        "/users",
        "/users/{id}/comments",
        "..."
    ]
}'
curl -d "'"${data}"'" -H "Content-Type: application/json" -X POST "${url}"

# blacklist with exclude
url="http://localhost/gateway/api?api_token=<api-token>"
data='{
    "url": "<url-to-openapi-yaml>",
    "exclude": [
        "/users",
        "/users/{id}/comments",
        "..."
    ]
}'
curl -d "'"${data}"'" -H "Content-Type: application/json" -X POST "${url}"
```

## List all your APIs

To get a list of all your offers you can log yourself in on the webpage or request them as a JSON response.

```bash
curl "http://localhost/gateway/api?api_token=<api-token>"
```

## Show API

To get the data of one of your offers you can log yourself in on the webpage or request them as a JSON response.

```bash
curl "http://localhost/gateway/api/<api-id>?api_token=<api-token>"
```

## Update API

An update is technically the following:
1. delete existing API
2. store new API

As the registration it is possible to pass the OpenAPI definition via file, text or url.

```bash
url="http://localhost/gateway/api/<api-id>?api_token=<api-token>"
data='{
    "url": "<url-to-openapi-yaml>"
}'
curl -d "'"${data}"'" -H "Content-Type: application/json" -X PUT "${url}"
```

Instead of PUT you can also you PATCH.

## Delete API

To delete an API offer just send a delete request.

```bash
curl -X DELETE "http://localhost/gateway/api/<api-id>?api_token=<api-token>"
```

## API Evaluation

Each resource is evaluated by its response or transfer time.

You can create a cron job to evaluate all resources periodically or start it manually.

With each resource changes, e.g. new API registration, the system will start an evaluation automatically.

```bash
# manually start api generation
php artisan api:evaluate
# or
./devops art api:evaluate
```

## Gateway Open API Definition

The gateway will allways generate a new openapi definition after API changes and api evaluations. This definition is avalible under [http://localhost/openapi.yaml](http://localhost/openapi.yaml).

```bash
# manually start api generation
php artisan api:generate-definition
# or
./devops art api:generate-definition
```
