# API Registration

## Table of Contents
<!--
1. [Authentication](#authentication)
2. [Get data via REST API](#get-data-via-rest-api)
3. [Get data via GraphQL](#get-data-via-graphql)
4. [Responses](#responses)
-->


# User / API Token

Get get an user or api token register yourself on the [registration page](http://localhost/register).

IMPORTANT: Copy and save the api token. Only the hash will be saved that means the token can not be restored if you lose it.


# API Definition

OpenAPI

https://swagger.io/specification/
https://editor.swagger.io/

Many avalible tools and converter
(e.g. raml to openapi)
https://openapi.tools/


# Register API

pass OpenAPI definition via
- file
- text
- url

Note: Response is saved api resource with its ID.

Note: REST resources should always be plural. But may REST API in this world ignore this rule. To match the resource user and users together and fix the singular form each resource name will be tried to pluralize.

## Change resource names
dictionary

## Resource whitelist blacklist

To restrict your offert resources you can you a whitelist or blacklist.

include
exclude

# List all your APIs

# Show API

# Update API

# Delete API

# API Evaluation
each resource:
transfer time

```bash
# manually start api generation
php art api:api:evaluate
```

# Gateway Open Api Definition
http://localhost/openapi.yaml

The gateway will allways generate a new openapi definition after API changes and api evaluations.

```bash
# manually start api generation
php art api:generate-definition
```
