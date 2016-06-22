List of all our Restful Horizon APIs

### LDAP APIs

 **1. /api/ldap/users/**

> | method | operation     | 
> |:------:|:-------------:|
> |  POST  | Create New Users in Active Directory        |

Request Parameter :

        {
            "users" : [
                {
                    "username" : "xyz",
                    "password": "p@ssw0rd",
                    "ou": "Police",
                    "dns":"naanal.local"
                },
                {
                    "username" : "abc",
                    "password": "p@ssrd",
                    "ou": "Police",
                    "dns":"naanal.local"
                },
            ]
        }

Response :

      [
          {
            "action": "creation",
            "addNewUser": "success",
            "addPassword": "success",
            "enableAccount": "success",
            "user": "xyz"
          },
          {
            "action": "creation",
            "addNewUser": "success",
            "addPassword": "success",
            "enableAccount": "success",
            "user": "abc"
          }
        ]