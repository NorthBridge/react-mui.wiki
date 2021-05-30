# Specs for 1.0 version

## Login page has field for username and password

## Login page Submits (POST) to api authentication endpoint

* If error, shows fail message to user
* If success, user is redirected to protected resources
* api endpoint url is drawn from env vars or possibly derived from domain name
* > The api is available in DEV right now, at https://northbridgetech.org/dev/nexus/api/auth/auth.php
* > SwaggerHub here: https://app.swaggerhub.com/apis/kdflint/nexus-auth/1.0.0#/
* > > Failed auth example: https://northbridgetech.org/dev/nexus/api/auth/auth?username=any&password=any
* > > Passing auth example: https://northbridgetech.org/dev/nexus/api/auth/auth?username=gooduser&password=any

## Login page links to a "Recover Username" page

## Login page links to a "Recover Password" page

## Recover Username page has field for email address
* POST to api recover endpoint, TBD

## Recover Password page has field for username
* POST to api reset endpoint, TBD

