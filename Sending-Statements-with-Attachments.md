An attachment is a digital artifact providing evidence of a learning experience. In some cases an attachment may logically be an important part of a learning record. Think of an essay, a video, etc. Another example of such an attachment is (the image of) a certificate that was granted as a result of an experience. It is useful to have a way to store these attachments in and retrieve them from an LRS. Clients have the option of including these artifacts as payloads in the request, or can host the attachment file externally and link it to an attachment field in the statement.

### Attachment Payloads

First, you need to find a library that will create multipart/mixed messages. The ADL LRS tests use the python mail module to create these. The first section of the example shows the statement being built, followed by creating the multipart message and calculating the hash of the attachment, then finally the last part of the example shows us adding the individual parts to the mixed message:
```
        stmt = {"actor":{"mbox":"mailto:tom@example.com"},
            "verb":{"id":"http://tom.com/verb/butted"},
            "object":{"id":"act:tom.com/objs/heads"},
            "attachments": [
            {"usageType": "http://example.com/attachment-usage/test",
            "display": {"en-US": "A test attachment"},
            "description": {"en-US": "A test attachment (description)"},
            "contentType": "text/plain; charset=utf-8",
            "length": 33,
            "sha2":""}]}

        message = MIMEMultipart(boundary="myboundary")
        txt = u"howdy.. this is a text attachment"
        txtsha = hashlib.sha256(txt).hexdigest()
        stmt['attachments'][0]["sha2"] = str(txtsha)
        
        stmtdata = MIMEApplication(json.dumps(stmt), _subtype="json", _encoder=json.JSONEncoder)
        textdata = MIMEText(txt, "plain", "utf-8")
        textdata.add_header("X-Experience-API-Hash", txtsha)
        message.attach(stmtdata)
        message.attach(textdata)
```
The over-arching content-type of the request must be multipart/mixed, and must contain a boundary. The boundary marks the beginning and end of the statement from the attachments themselves. Another important field in the statement that must be present when including attachments is the sha2 field. Simply take the hash of your attachment, and make that the value of your sha2 field. The last portion of the example consists of the creation of the statement as a JSON part, and the actual attachment as a plain text part. Be sure for each attachment being added that you include the X-Experience-API-Hash header. Finally we attach both parts to the multipart message.

```
        request = post(url="XAPI/statements", content=message.as_string(),
            content_type="multipart/mixed", Authorization={...}, X_Experience_API_Version="1.0.0")
```

When the request is created, the content of it is converted to a string, and the content_type is marked as multipart/mixed. If you want to add more than one attachment, you would simply repeat the process of creating another part of the message, hashing it to create your sha2 field and header, and adding it to the multipart message. Remember, for every attachment included, it must be represented in the attachments field in the statement itself.

### External Attachments

Attachments can also be hosted externally and just referenced by the statement. The statement is formatted as the example above except instead of having a sha2 field, it must contain a fileUrl field:

```
        stmt = {"actor":{"mbox":"mailto:tom@example.com"},
            "verb":{"id":"http://tom.com/verb/butted"},
            "object":{"id":"act:tom.com/objs/heads"},
            "attachments": [
            {"usageType": "http://example.com/attachment-usage/test",
            "display": {"en-US": "A test attachment"},
            "description": {"en-US": "A test attachment (description)"},
            "contentType": "text/plain; charset=utf-8",
            "length": 33,
            "fileUrl": "http://my/file/url"}]}
```

The only requirement here is the fileURL value must be a valid IRL. The request is sent just like a normal statement request with content_type as application/json:

```
        response = post(url="XAPI/statements", content=json.dumps(stmt), content_type="application/json",
            Authorization={...}, X_Experience_API_Version="1.0.0")
```