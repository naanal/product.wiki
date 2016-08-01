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
	    "computer": "shan,WIN-46RBIGNC9DF",
	    "group": [
	      "CN=allow,OU=groups,OU=Police,DC=naanal,DC=local"
	    ],
	    "lastLogon": "2016-07-04 05:36:38",
	    "mail": null,
	    "status": 66048,
	    "user_dn": "CN=shan,OU=Police,DC=naanal,DC=local",
	    "username": "shan"
	  },
	  {
	    "computer": "WIND,WIN-46RBIGNC9DF",
	    "group": [
	      "CN=normalusers,OU=groups,OU=Police,DC=naanal,DC=local",
	      "CN=allow,OU=groups,OU=Police,DC=naanal,DC=local"
	    ],
	    "lastLogon": "1601-01-01 00:00:00+00:00",
	    "mail": "----",
	    "status": 512,
	    "user_dn": "CN=r1,OU=users,OU=Police,DC=naanal,DC=local",
	    "username": "r1"
	  },
	  {
	    "computer": "MYLAP-PC,WIN-46RBIGNC9DF",
	    "group": [
	      "CN=normalusers,OU=groups,OU=Police,DC=naanal,DC=local",
	      "CN=allow,OU=groups,OU=Police,DC=naanal,DC=local"
	    ],
	    "lastLogon": "1601-01-01 00:00:00+00:00",
	    "mail": "----",
	    "status": 512,
	    "user_dn": "CN=r2,OU=users,OU=Police,DC=naanal,DC=local",
	    "username": "r2"
	  },
	  {
	    "computer": "SHAN,WIN-46RBIGNC9DF",
	    "group": [
	      "CN=normalusers,OU=groups,OU=Police,DC=naanal,DC=local",
	      "CN=allow,OU=groups,OU=Police,DC=naanal,DC=local"
	    ],
	    "lastLogon": "1601-01-01 00:00:00+00:00",
	    "mail": "hindu@gmial.com",
	    "status": 512,
	    "user_dn": "CN=hindu,OU=users,OU=Police,DC=naanal,DC=local",
	    "username": "hindu"
	  }
	]

***

> ##### Create New Users

> | method | operation     | 
> |:------:|:-------------:|
> | POST   | Create New Users in Active Directory        |


**Without VM Mapping**

Request Parameter :

      {
	      "users":[
		  {
		      "username": "abc",
		      "password":"p@ssw0rd",
		      "mail":"abc@gmial.com"
		  },
		  {
		      "username": "tamil",
		      "password":"p@ssw0rd"
		  }
		  ],
		"isAssignVm":"False",
		"isAutoMap":"True"
	}

Response :

      [
          {
            "action": "creation",
            "status: "abc successfully created",
            "user": "abc",
            "user_dn": "cn=abc,ou=users,ou=Police,dc=naanal,dc=local"
          },
          {
            "action": "creation",
            "status: "tamil successfully created",
            "user": "tamil",
            "user_dn": "cn=tamil,ou=users,ou=Police,dc=naanal,dc=local"

          }
        ]

**Auto Assign VMs**

Request Parameter :

      {
	      "users":[
		  {
		      "username": "abc",
		      "password":"p@ssw0rd",
		      "mail":"abc@gmial.com"
		  },
		  {
		      "username": "hindu",
		      "password":"p@ssw0rd"
		  },
		   {
		      "username": "xyz",
		      "password":"p@ssw0rd",
		  }
		  ],
		"isAssignVm":"True",
		"isAutoMap":"True"
	}

Response :

      [
          {
            "action": "creation",
            "status: "abc successfully created and WIN-7 is assigned.",
            "user": "abc",
            "user_dn": "cn=abc,ou=users,ou=Police,dc=naanal,dc=local"
          },
          {
            "action": "creation",
            "status": "entryAlreadyExists while creating hindu",
            "user": "hindu",
             "user_dn": "cn=hindu,ou=users,ou=Police,dc=naanal,dc=local"
          },
          {
            "action": "creation",
            "status: "xyz successfully created and WIN-8 is assigned.",
            "user": "xyz",
            "user_dn": "cn=xyz,ou=users,ou=Police,dc=naanal,dc=local"
          }
        ]

**Manually Assign VMs**

Request Parameter :

      {
	      "users":[
		  {
		      "username": "abc",
		      "password":"p@ssw0rd",
		      "mail":"<bc@gmial.com",
              "computer": "WINLAP"
		  },
		  {
		      "username": "hindu",
		      "password":"p@ssw0rd",
              "computer": "MyLAP-PC"
		  }
		  ],
		"isAssignVm":"True",
		"isAutoMap":"False"
	}

Response :

      [
          {
            "action": "creation",
            "status: "abc successfully created and WINLAP is assigned.",
            "user": "abc",
            "user_dn": "cn=abc,ou=users,ou=Police,dc=naanal,dc=local"
          },
          {
            "action": "creation",
            "status": "hindu successfully created and MyLAP-PC is assigned.",
            "user": "hindu",
             "user_dn": "cn=hindu,ou=users,ou=Police,dc=naanal,dc=local"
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
                    "user_dn":"CN=xman,OU=Police,DC=naanal,DC=local",
                    "username":"xman"
                },
                {
                    "username":"xyz",
                    "user_dn":"CN=xyz,OU=Police,DC=naanal,DC=local"
                }
            ],
            "enable":"False"
        }

Response :

      [
          {
            "action": "disable",
            "status: "success",
            "user": "xman"
          },
          {
            "action": "disable",
            "status": "success",
            "user": "xyz"
          }
        ]

> ##### Enable users

> | method | operation     | 
> |:------:|:-------------:|
> |  DELETE  | Enable in Active Directory        |

Request Parameter :

        {
            "users" : [
                {
                    "user_dn":"CN=xman,OU=Police,DC=naanal,DC=local",
                    "username":"xman"
                },
                {
                    "username":"xyz",
                    "user_dn":"CN=xyz,OU=Police,DC=naanal,DC=local"
                }
            ],
            "enable":"True"
        }

Response :

      [
          {
            "action": "Enable",
            "status: "success",
            "user": "xman"
          },
          {
            "action": "enable",
            "status": "success",
            "user": "xyz"
          }
        ]


> ##### change DN  of the user:

> | method | operation     | 
> |:------:|:-------------:|
> | PATCH   | Change the Dn,SamAccountName,userPrincipalName        |

Request Parameter :

        {
              "user_dn":"CN=xyz,OU=Police,DC=naanal,DC=local",
              "password":"",
              "email":"shan@gmail.com",
              "new_username":"shan1",
              "change_pswd":"False",
              "change_dn" : "True"
        }

Response :

       [
          "success",
          "success",
          "success"
        ]




> ##### reset the password of the  user from ADMIN GUI:

> | method | operation     | 
> |:------:|:-------------:|
> | PATCH   | Change the user password by change the unicodepwd attribute      |

Request Parameter :

        {
             "user_dn":"CN=XXX,CN=Users,DC=naanal,DC=local",
             "password":"p@ssw0rd1",
             "email":"",
             "new_username":"",
             "change_pswd":"True",
             "change_dn" : "Flase"
        }

Response :

       [
          "success"          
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
            "username": "raja",
	    "status": "not available"
	  },
	  {
	    "computername": "WINDOWS-2",
	    "dn": "CN=WINDOWS-2,CN=Computers,DC=naanal,DC=local",
             "username": "shan",
	    "status": "not available"
	  },
	  {
	    "computername": "MYLAP-PC",
	    "dn": "CN=MYLAP-PC,CN=Computers,DC=naanal,DC=local",
            "username": "soundar",
	    "status": "not available"
	  },
	  {
	    "computername": "NAANAL-PC",
	    "dn": "CN=NAANAL-PC,CN=Computers,DC=naanal,DC=local",
            "username": "sounda1",
	    "status": "not available"
	  },
	  {
	    "computername": "GVPC",
	    "dn": "CN=GVPC,CN=Computers,DC=naanal,DC=local",
            "username": "soundar6",
	    "status": "not available"
	  },
	  {
	    "computername": "SQUID",
	    "dn": "CN=SQUID,CN=Computers,DC=naanal,DC=local",
            "username": "mani",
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
		"map" : [ 
		    {
		        "user_dn":"CN=user1,OU=users,OU=Police,DC=naanal,DC=local"
		    },
		    {
		        "user_dn":"CN=user2,OU=users,OU=Police,DC=naanal,DC=local"
		    }
		        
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



### ADMINEVENT APIs

#### 1. /api/log/
> ##### List Events performed by admin users

> | method | operation     | 
> |:------:|:-------------:|
> | GET   | List events from admin.log file       |

Request Parameter : None

Response :

     [
      {
      "asctime": "2016-07-29 12:44:46,665",
      "clientip": "192.168.1.23",
      "levelname": "INFO",
      "message": "Disable user:: ins",
      "username": "admin"
       },
     {
      "asctime": "2016-07-29 12:44:46,670",
      "clientip": "192.168.1.23",
      "levelname": "INFO",
      "message": "Status Disable user :: ins success",
      "username": "admin"
      },
      {
      "asctime": "2016-07-29 12:44:46,670",
      "clientip": "192.168.1.23",
      "levelname": "INFO",
      "message": "Disable user:: yettu",
      "username": "admin"
      }
      ]

***
