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

> High availability of Active Directory Domain Controller is **NOT** ensured here. If the Windows Server VM goes down then users can't login into their Desktop VM

#### What is to be Done ?

1.    Admin can create, update, delete User either in Active Directory or in Admin Dashboard.
2.    Admin can map a unused VM to a user.
3.    Admin can delete VM if the user account get disabled or deleted
  
#### How is to be Done ?

  We are going to write REST APIs for all backend process, maintain some database records and angular for frontend.

 **Database Records :**

Database Name: vdi


1. Enabled/Disabled Users list

> tablename: users

> | id | name (Unique) | status |
> |:--:|:-------------:| ------:|
> | 0  | user-1        |   1    |
> | 1  | user-2        |   0    |
> | 2  | user-3        |   1    |
> | 2  | user-4        |   1    |

> Note: status 0 - disabled users, status 1- enabled users.

> Possible Future Changes - user table may contain group or Organizational unit that the user belongs to.

With the help of LDAP, Users are continuously retrieved from Active Directory and stored in local database for every 30 second. (We have to continuously sync our db with active directory so that changes made in AD reflected in local db )

2. User-VM Mapping 