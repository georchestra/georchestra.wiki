# Technical specification of webservices in admin console

## Service list

* Email list : /ldapadmin/{recipient Ldap UUID}/emails ***implemented***
* Send an email : /ldapadmin/{recipient Ldap UUID}/sendEmail ***implemented***
* Template list : ***Not specified***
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
      [{"id":2,
        "body":"Hello !",
        "subject":"Hello",
        "attachments":[],
        "recipient":"98192574-18d0-1035-8e10-c310a114ab8f",
        "sender":"71274974-154a-4585-8540-c12587414ab8f"},
       {"id":3,
        "body":"New features list ...",
        "subject":"New feature",
        "attachments":[{"id":14,"name":"Admin.pdf"},{"id":18,"name":"Licence.txt"}],
        "recipient":"98192574-18d0-1035-8e10-c310a114ab8f",
        "sender":"71274974-154a-4585-8540-c12587414ab8f"}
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
        "name":"Licence.pdf"},
       {"id":3,
        "name":"Admin.pdf"}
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
