List of all our Restful Horizon APIs

### LDAP APIs

#### 1. /api/ldap/users/

> ##### List Users

> | method | operation     | 
> |:------:|:-------------:|
> | GET   | List users from Active Directory        |

Request Parameter : None

Response :

	[
	  {
	    "computer": null,
	    "dn": "CN=Administrator,CN=Users,DC=naanal,DC=local",
	    "status": 512,
	    "username": "Administrator"
	  },
	  {
	    "computer": null,
	    "dn": "CN=raja,OU=users,OU=Police,DC=naanal,DC=local",
	    "status": 512,
	    "username": "raja"
	  },
	  {
	    "computer": "MYLAP-PC",
	    "dn": "CN=u1,OU=users,OU=Police,DC=naanal,DC=local",
	    "status": 512,
	    "username": "u1"
	  },
	  {
	    "computer": "GVPC",
	    "dn": "CN=u2,OU=users,OU=Police,DC=naanal,DC=local",
	    "status": 512,
	    "username": "u2"
	  },
	  {
	    "computer": null,
	    "dn": "CN=m3,OU=users,OU=Police,DC=naanal,DC=local",
	    "status": 512,
	    "username": "m3"
	  },
	  {
	    "computer": "WINDOWS-2",
	    "dn": "CN=m4,OU=users,OU=Police,DC=naanal,DC=local",
	    "status": 512,
	    "username": "m4"
	  },
	  {
	    "computer": "NAANAL-PC",
	    "dn": "CN=m5,OU=users,OU=Police,DC=naanal,DC=local",
	    "status": 512,
	    "username": "m5"
	  }
	]

***

> ##### Create New Users

> | method | operation     | 
> |:------:|:-------------:|
> | POST   | Create New Users in Active Directory        |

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
            "status: "success",
            "user": "xyz"
          },
          {
            "action": "creation",
            "status": "entryAlreadyExist in the users",
            "user": "abc"
          }
        ]

***

> ##### Disable users

> | method | operation     | 
> |:------:|:-------------:|
> |  DELETE  | Disable in Active Directory        |

Request Parameter :

        {
            "users" : [
                {
                    "username" : "xyz",
                    "ou": "Police"
                },
                {
                    "username" : "raja",
                    "ou": "Police",
                },
            ]
        }

Response :

      [
          {
            "action": "disable",
            "status: "success",
            "user": "xyz"
          },
          {
            "action": "disable",
            "status": "success",
            "user": "abc"
          }
        ]

#### 2. /api/ldap/computers/

> ##### List Computers

> | method | operation     | 
> |:------:|:-------------:|
> | GET   | List of all computers in Active Directory        |

Request Parameter : None

Response :

     [
	  {
	    "computername": "WIND",
	    "dn": "CN=WIND,CN=Computers,DC=naanal,DC=local",
	    "status": "not available"
	  },
	  {
	    "computername": "WINDOWS-2",
	    "dn": "CN=WINDOWS-2,CN=Computers,DC=naanal,DC=local",
	    "status": "not available"
	  },
	  {
	    "computername": "MYLAP-PC",
	    "dn": "CN=MYLAP-PC,CN=Computers,DC=naanal,DC=local",
	    "status": "not available"
	  },
	  {
	    "computername": "NAANAL-PC",
	    "dn": "CN=NAANAL-PC,CN=Computers,DC=naanal,DC=local",
	    "status": "not available"
	  },
	  {
	    "computername": "GVPC",
	    "dn": "CN=GVPC,CN=Computers,DC=naanal,DC=local",
	    "status": "not available"
	  },
	  {
	    "computername": "SQUID",
	    "dn": "CN=SQUID,CN=Computers,DC=naanal,DC=local",
	    "status": "available"
	  }
	]

#### 3. /api/ldap/available_computers/

> ##### List Available Computers

> | method | operation     | 
> |:------:|:-------------:|
> | GET   | List of all unassigned computers in Active Directory        |

Request Parameter : None

Response :

	[
	  {
	    "computername": "SQUID",
	    "dn": "CN=SQUID,CN=Computers,DC=naanal,DC=local"
	  }
	]

#### 4. /api/ldap/map/

> ##### Map User(s) to Computer(s)

> | method | operation     | 
> |:------:|:-------------:|
> | POST   | User - Computer assignment        |

Note: User is automatically added to "allowed" group in order to enable logon permission.

_**Manually Assign Computers**_

Request Parameter : 

	{
		"map" : [ 
		    {
		        "user_dn":"CN=user1,OU=users,OU=Police,DC=naanal,DC=local",
		        "computer" : "WIND"
		    },
		    {
		        "user_dn":"CN=user2,OU=users,OU=Police,DC=naanal,DC=local",
		        "computer" : "SQUID"
		    }
		        
		  ],
		  
		"autoMap" : "False"
	}


Response :

	[
	  {
	    "action": "maping",
	    "assigned_computer": "WIND",
	    "status": "success",
	    "user": "CN=user1,OU=users,OU=Police,DC=naanal,DC=local"
	  },
	  {
	    "action": "maping",
	    "assigned_computer": "SQUID",
	    "status": "success",
	    "user": "CN=user2,OU=users,OU=Police,DC=naanal,DC=local"
	  }
	]

_**Automatically Assign Computers**_

Request Parameter : 

	{
		"map" : [ "CN=user1,OU=users,OU=Police,DC=naanal,DC=local",
		          "CN=user2,OU=users,OU=Police,DC=naanal,DC=local"
		  ],
		  
		"autoMap" : "True"
	}


Response :

	[
	  {
	    "action": "maping",
	    "assigned_computer": "MYLAP-PC",
	    "status": "success",
	    "user": "CN=user1,OU=users,OU=Police,DC=naanal,DC=local"
	  },
	  {
	    "action": "maping",
	    "assigned_computer": "WIN7",
	    "status": "success",
	    "user": "CN=user2,OU=users,OU=Police,DC=naanal,DC=local"
	  }
	]