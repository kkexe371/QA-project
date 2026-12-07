# REST API Testing

## Overview

I practised REST API testing with Postman and API documentation in a sandbox environment. The checks covered authentication, updating a record, and creating a test account.

## Checks

- Verified HTTP status codes and JSON response fields.
- Checked that a successful sign-in returned an access token.
- Checked that an update returned the requested value.
- Checked that account creation did not return a password.

## Recorded results

- Sign-in: HTTP 200; 2 of 2 Postman checks passed.
- Record update: HTTP 200; the response showed the updated value.
- Test account creation: HTTP 201; 4 of 4 Postman checks passed.

## Collection

- [`Sample-REST-API-Tests.postman_collection.json`](Sample-REST-API-Tests.postman_collection.json): a sanitized Postman v2.1 template with ten example requests.

## Run the template

Import the JSON into Postman, then replace the reserved `baseUrl` placeholder with an authorized sandbox URL. Set `accessToken` and `password` locally in Postman; do not commit real values or environment exports.

The collection uses generic routes and sample data. It is a template and will not run against the original service without adapting it to an authorized test API.

No company names, private URLs, access tokens, or credentials are included.
