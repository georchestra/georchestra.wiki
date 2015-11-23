# Technical specification of webservices in admin console

## Service list

* Email list : /ldapadmin/{recipient Ldap UUID}/emails ***implemented***
* Send an email : /ldapadmin/{recipient Ldap UUID}/sendEmail ***implemented***
* Template list : ***implemented***
* Attachments list : ***implemented***
* Maybe we also need a service to convert Ldap name (uid=testadmin,ou=users,dc=georchestra,dc=org) to entryUUID (98192574-18d0-1035-8e10-c310a114ab8f) ***Not specified***

## Emails management

We have several webservices in order to manage emails :

### emails listing webservice
* URL : /ldapadmin/{recipient Ldap UUID}/emails 

_example: http://localhost:8180/ldapadmin/98192574-18d0-1035-8e10-c310a114ab8f/emails_
* Method : GET
* Response type : JSON 

Response format : 
```json
    {"emails":
      [{
        "sender": "98192574-18d0-1035-8e10-c310a114ab8f",
        "id": 51,
        "body": "qsdfqsdfqsf",
        "subject": "Hello",
        "attachments": [
            {
                "id": 42,
                "name": "intelij.jpeg",
                "mimeType": "image/jpeg",
                "size": 30218
            },
            {
                "id": 43,
                "name": "intelij.jpeg",
                "mimeType": "image/jpeg",
                "size": 30218
            }
        ],
        "date": "2015-11-23 16:40:22.957",
        "recipient": "9818af68-18d0-1035-8e0e-c310a114ab8f"
    },
       {
        "sender": "98192574-18d0-1035-8e10-c310a114ab8f",
        "id": 52,
        "body": "Hello ça va ?",
        "subject": "Hi men :!",
        "attachments": [{
            "id": 44,
            "name": "intelij.jpeg",
            "mimeType": "image/jpeg",
            "size": 30218
        }],
        "date": "2015-11-23 16:44:18.543",
        "recipient": "9818af68-18d0-1035-8e0e-c310a114ab8f"
    }
       ]
    }
```


### email sending webservice
This service use POST request on following URL : 
* URL : /ldapadmin/{recipient Ldap UUID}/sendEmail 

_example :  http://localhost:8180/ldapadmin/98192574-18d0-1035-8e10-c310a114ab8f/sendEmail_

This service needs following parameters :
* subject : email subject
* content : content of email
* attachments : Comma separated list of attachments numeric identifier. Ex: 14,18

This service will respond with HTTP 200 code and "Ok :" followed by new email identifier

### attachments listing webservice
* URL : /ldapadmin/attachments

_example: http://localhost:8180/ldapadmin/attachments_
* Method : GET
* Response type : JSON 

Response format : 
```json
    {"attachments":
      [{"id":2,
        "name":"Licence.pdf",
        "mimeType": "application/pdf"},
       {"id":3,
        "name":"Admin.pdf",
        "mimeType": "image/jpeg"}
       ]
    }
```

### template listing webservice
* URL : /ldapadmin/emailTemplates

_example: http://localhost:8180/ldapadmin/emailTemplates_
* Method : GET
* Response type : JSON 

Response format : 
```json
    {"templates":
      [{"id":2,
        "name":"Welcome",
        "content":"Bienvenue, a vous"},
       {"id":3,
        "name":"Bye bye",
        "content":"Vos droits ont été supprimés!"}
       ]
    }
```
