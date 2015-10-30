# ADL LRS Webhooks

Traditionally every xAPI client has to ask the LRS for a specific set of statements to report on. With our webhooks, loosely based from GitHub webhooks, users can create statement filters that filter all incoming statements from that user and pushes them to the user-given client endpoint.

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
	“content-type”: “application/json”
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
* content-type - LRS will deliver the JSON payload directly in the body of the POST (only one supported so far)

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
	    “content-type”: “application/json”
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
Content-Type: "application/json" (default.. also client provided config.content-type)

{
    “id”: UUID, (hook id)
    "statements": [{statement}, {statement}, ...]
}
```

## Retrieve Hook(s)
Returns all of your registered webhooks
```
GET /xapi/me/statements/hooks

[{hook object}, {hook object}, ...]
```
### Single hook
Returns the requested hook by id
```
GET /xapi/me/statements/hook/:id

{hook object}
```