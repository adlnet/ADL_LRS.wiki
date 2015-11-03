# ADL LRS Webhooks

Traditionally every xAPI client has to ask the LRS for a specific set of statements to report on. With our webhooks, loosely based from GitHub webhooks, users can create statement filters that filter all incoming statements from that user and pushes them to the user-given client endpoint.
_NOTE: The webhooks are in a separate branch from master. For more information on our webhooks please visit [here](http://google.com)._

## API

### Registering

**Client Request to LRS**
```
POST /xapi/me/statements/hooks
Content-Type: "application/json"
Authorization: "Basic yaddayadda="

{
	“name”: “foo hook request”,
	“config”: {
	    “endpoint”: “http://client/endpoint”,
	    “content-type”: “json”, (either json or form, if none given defaults to json)
	    “secret”: “secret”, (this is optional)
        },
	“filters”:{
            “actor”: [{agent object}, {agent object}],
            “verb”: [{verb object}, {verb object}],
            “object”: [{statement_object object}, {statement_object object}],
           “related: [{activity object}, {agent object}, {and:[{agent object}, {activity object}]}]	
        }
}
```

* name - the name of your webhook
* endpoint - address of your client that will accept the statements
* content-type - LRS will deliver the JSON payload directly in the body of the POST if value is 'json', else if it is 'form' the body will have 'payload' as a single form parameter and the JSON as its value
* secret - an optional value. if given a secret key, when returning statements the LRS will set a X-LRS-Signature header value with the HMAC hex digest of the body, using this secret config option as the key
* filters - see below

**LRS Response Back to Client**
```
Status: 201 Created
Location: https://adlnet.gov/xapi/me/statements/hooks/{hook id}

{
	“id”: :id,
	“url”: “https://lrs.adlnet.gov/xapi/me/statements/hooks/:id” (same as Location),
	“name”: “foo hook request”,
	“config”: {
	    “endpoint”: “http://client/endpoint”,
	    “content-type”: “json”,
	    “secret”: “secret”, (if given previously)
        },
	“filters”:{
            “actor”: [{agent object}, {agent object}],
            “verb”: [{verb object}, {verb object}],
            “object”: [{statement_object object}, {statement_object object}],
            “related: [{activity object}, {agent object}, {and:[{agent object}, {activity object}]}]	
        },
	“created_at”: iso date/time,
	“updated_at”: iso date/time
}
```
The response from the LRS contains the same hook data the user sent, plus the created_at, updated_at, url, and id fields.

## Returning Data
**LRS Request to Registered Clients**

```
POST client/endpoint (client provided config.endpoint)
X-LRS-Signature: "hash"
Content-Type: "application/json" (default.. also client provided config.content_type)

{
    “id”: UUID, (hook id)
    "statements": [{statement}, {statement}, ...]
}
```

## Retrieve Hook(s)
Returns all of your registered webhooks
```
GET /xapi/me/statements/hooks
Authorization: "Basic yaddayadda="

(LRS Returns)
201
[{hook object}, {hook object}, ...]
```
### Single hook
Returns the requested hook by id
```
GET /xapi/me/statements/hook/:id
Authorization: "Basic yaddayadda="

(LRS Returns)
201
{hook object}
```

## Delete Hook
```
DELETE /xapi/me/statements/hook/:id
Authorization: "Basic yaddayadda="

(LRS Returns)
204
' '
```

## Filtering
The webhook filtering works differently than the xAPI querying API in the spec. There are four main fields: **actor**, **verb**, **object**, and **related**. The first three are each arrays containing objects of that field. Each object in the array is searched for and 'OR'd together. For example:
```
“filters”:{
    “actor”: [{agent object}],
}
**Translates to**
GET statements WHERE actor == agent object

Give me all the statements whose actor is agent.


"filters":{
    "actor": [{agent object 1}, {agent object 2}],
}
**Translates to**
GET statements WHERE actor == agent object 1 OR actor == agent object 2

Give me all of the statements whose actor is agent 1 or agent 2.
```

When multiple fields are listed, each field is 'AND'd together. For example:
```
"filters":{
    "actor": [{agent object 1}, {agent object 2}],
    "verb": [{verb object 1}, {verb object 2}],
}
**Translates to**
GET statements WHERE (actor == agent object 1 OR actor == agent object 2) AND (verb.id == verb object 1.id OR verb.id == verb object 2.id)

Give me all the statements whose actor is agent 1 or agent 2 and whose verb is either verb 1 or verb 2.
```

The related field is a bit different. The array for the related field can contain both actor/object objects as well as objects that have 'and' or 'or' as keys. When given an actor/object in the related array, it will perform a query exactly like the related_agent and related_activity parameters in the xAPI query API.  For example:
```
"filters":{
    "verb": [{verb object 1}, {verb object 2}],
    "related": [{agent object 1}, {"and": [{activity object 1}, {activity object 2}]}]
}
**Translates to**
GET statements WHERE (verb.id == verb object 1.id OR verb.id == verb object 2.id) AND ((activity object 1 IN context activities OR activity object 1 IN substatement context activities OR object.id == activity object 1.id OR substatement object.id == activity object1.id) OR (activity object 2 IN context activities OR activity object 2 IN substatement context activities OR object.id == activity object 2.id OR substatement object.id == activity object2.id))

Give me all of the statements whose verbs are verb 1 or verb 2 and whose instructor is agent 1 or where they follow the activity 1 or activity 2 profiles.


"filters":{
    "related":  [{"and": [{activity object 1}, {"or":[{activity object 2}, {activity object 3}]}]}]

}
**Translates to**
GET statements WHERE (activity object 1 IN context activities OR activity object 1 IN substatement context activities OR object.id == activity object 1.id OR substatement object.id == activity object1.id) AND ((activity object 2 IN context activities OR activity object 2 IN substatement context activities OR object.id == activity object 2.id OR substatement object.id == activity object 2.id) OR ((activity object 3 IN context activities OR activity object 3 IN substatement context activities OR object.id == activity object 3.id OR substatement object.id == activity object 3.id)))

Give me all the statements in the context of activity object 1 that follows the activity object 2 or activity object 3 profile.
```