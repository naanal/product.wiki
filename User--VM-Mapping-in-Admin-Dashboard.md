## How to Map a Active Directory user to Openstack VM ?

The Below article explain about how to map a User in Active Directory to a Virtual Machine (aka instance) in Openstack.

#### Prerequisite Knowledge

   * Basic Knowlege in LDAP
   * Basic Understanding of Active Directory
   * Familiarity with Python, Django and Angular
   * Openstack Horizon workflow
   * Go through [Useful Resources](https://github.com/naanal/product/wiki/Useful-Resources#lightweight-directory-access-protocol-ldap-and-active-directory-ad)

#### Setup Explanation

  All Windows Desktop and Windows Server are running as VMs in Openstack. Every Windows Desktop VM must join to Active Directory Domain. (This Process is achieved during the VM Creation Process using this [script]() )

![setup](https://github.com/naanal/product/blob/master/doc/vdi.png)


#### What is to be Done ?

1.    Admin can create, update, delete User either in Active Directory or in Admin Dashboard.
2.    Admin can map a unused VM to a user.
3.    Admin can delete VM if the user account get disabled or deleted
  
#### How is to be Done ?

  We are written REST APIs that directly query records from AD using ldap3 and angular for frontend.

***

 **REST API :**

> 1. api/ldap/users

>    | Method | URL                       |  Explanation                                             |
>    |:------:|:-------------------------:|:--------------------------------------------------------:|
>    | GET    | [/ldap/users](https://github.com/naanal/product/wiki/REST-APIs#list-users)           |  List of users                                           |
>    | POST   | [/ldap/users](https://github.com/naanal/product/wiki/REST-APIs#create-new-users)           |  Create a new User                                       |
>    | PUT    | [/ldap/users]()           |  Update a existing User (like rename, change password)   |
>    | DELETE | [/ldap/users](https://github.com/naanal/product/wiki/REST-APIs#disable-users)           |  Disable or Delete User                                  |

> 2. api/ldap/computers


>    | Method | URL                           |  Explanation                                               |
>    |:------:|:-----------------------------:|:----------------------------------------------------------:|
>    | GET    | [/ldap/computers](https://github.com/naanal/product/wiki/REST-APIs#list-computers)            |  list of all computers with available status              |


> 3. api/ldap/available_computers


>    | Method | URL                           |  Explanation                                               |
>    |:------:|:-----------------------------:|:----------------------------------------------------------:|
>    | GET    | [/ldap/available_computers](https://github.com/naanal/product/wiki/REST-APIs#list-available-computers) |  list of all available computers                                    |


> 4. api/ldap/map


>    | Method | URL                           |  Explanation                                               |
>    |:------:|:-----------------------------:|:----------------------------------------------------------:|
>    | POST   | [/ldap/map](https://github.com/naanal/product/wiki/REST-APIs#map-users-to-computers)                 |  Map a user to a Vm or Auto Mapping users to available vms |


***

 **Front End Angular Development :**

1. Create a dashboard called users.
2. Create a form for user/users creation.
3. Create a form for User-VM Mapping.
4. List page for users and their vm with filter options (like list of allocated, unallocated vms etc..,)


**Backend End Django Development :**

1. Write Global Configurations such as ldap server IP, AD Admin username/password etc.., in `product/admin/dashboard/openstack_dashboard/settings.py`
2. Enable mysql db in settings.py and also use django models in horizon dashboard for database operations. 
3. Write Restful APIs in `product/admin/dashboard/openstack_dashboard/api/rest/vdi.py`