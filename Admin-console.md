# Technical specification of webservices in admin console

## Emails management

We have several webservices in order to manage emails :

### emails listing webservice
* URL : /ldapadmin/{recipient Ldap UUID}/emails 

_example: http://localhost:8180/ldapadmin/98192574-18d0-1035-8e10-c310a114ab8f/emails_
* Method : GET
* Response type : JSON 

Response format : 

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