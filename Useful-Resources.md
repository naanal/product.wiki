### Lightweight Directory Access Protocol (LDAP) and Active Directory (AD)

**Video Tutorials**

   + [Active Directory Directory Services Structure](https://www.youtube.com/watch?v=lFwek_OuYZ8) by Eli The Computer Guy
   + [Active Directory Infrastructure](https://www.youtube.com/watch?v=hxgz7MR7MGQ) by Eli The Computer Guy
   + In our OwnCloud you can find many tutorials on AD under Training/Servers

**Discussions**

  + [LDAP vs AD](http://stackoverflow.com/questions/663402/what-are-the-differences-between-ldap-and-active-directory)
  + [ADAM, Active Directory, LDAP, ADFS, Identity](http://stackoverflow.com/questions/4619911/adam-active-directory-ldap-adfs-identity?rq=1)
  + [What is CN, OU, DC ?](http://stackoverflow.com/questions/18756688/what-are-cn-ou-dc-in-an-ldap-search)
  + [What is LDAP ?](http://www.gracion.com/server/whatldap.html)
  + [ldap](http://stackoverflow.com/questions/tagged/ldap), [ldap-query](http://stackoverflow.com/questions/tagged/ldap-query)
  + OU vs Groups [1](https://blog.varonis.com/the-difference-between-organizational-units-and-active-directory-groups/), [2](http://www.windowsecurity.com/articles-tutorials/authentication_and_encryption/back-basics-groups-vs-organizational-units-active-directory.html)
  + [Deny and allow workstation logons with Group Policy](https://4sysops.com/archives/deny-and-allow-workstation-logons-with-group-policy/)
  + [AD Basics](https://zappytech.wordpress.com/2013/03/19/active-directory-basics/)
  + Enable Remote Desktop Connections [1](http://www.petenetlive.com/KB/Article/0000043), [2](http://www.seanlabrie.com/2011/use-group-policy-to-enable-remote-desktop-connection-on-a-group-of-pcs/)

**Documentations**

 + [LDAP3](http://ldap3.readthedocs.io/)
 + Packtpub Tutorial on python-ldap [1](https://www.packtpub.com/books/content/python-ldap-applications-part-1-installing-and-configuring-python-ldap-library-and-bin), [2](https://www.packtpub.com/books/content/configuring-and-securing-python-ldap-applications-part-2), [3](https://www.packtpub.com/article/python-ldap-applications-more-ldap-operations-and-the-ldap-url-library), [4](https://www.packtpub.com/article/python-ldap-applications-ldap-schema) 
 + [LDAP Programming in Python](https://www.linuxjournal.com/article/6988)

>  Note : **I recommend to use ldap3 to access AD.** It's little simple and having good documentation when compared to native python-ldap

**Sample Python LDAP Scripts**
 + [Python-Ldap](http://www.grotan.com/ldap/python-ldap-samples.html)
 + [User Binding](https://github.com/naanal/reference/blob/master/python-scripts/ldap/1.%20binding.py)
 + [List Users](https://github.com/naanal/reference/blob/master/python-scripts/ldap/2.%20user_list.py)
 + [Create New User](https://github.com/naanal/reference/blob/master/python-scripts/ldap/4.%20user_creation.py)
 + [Delete User](https://github.com/naanal/reference/blob/master/python-scripts/ldap/6.%20user_deletion.py)
 + [Change User Password](https://github.com/naanal/reference/blob/master/python-scripts/ldap/5.%20modify_password.py)
 + [List All Organizational Unit](https://github.com/naanal/reference/blob/master/python-scripts/ldap/3.%20ou_list.py)

**Django LDAP Authentication**
 + [Documentation](https://pythonhosted.org/django-auth-ldap/). Poor Documenation :-1: 
 + [Configuration Explanation](http://www.spannerbracket.com/wordpress/?p=40)
 + Third Party Useful Repos [django-python3-ldap](https://github.com/etianen/django-python3-ldap/blob/master/django_python3_ldap)
 + [django-auth-ldap](http://stackoverflow.com/questions/tagged/django-auth-ldap)

### DEVSTACK
 + [Change endpoint IP addresses after OpenStack installation with DevStack](http://www.symantec.com/connect/blogs/change-endpoint-ip-addresses-after-openstack-installation-devstack)

### Horizon
 + [Horizon RESTAPI](https://wiki.openstack.org/wiki/Horizon/RESTAPI)

### Using Openstack API from Javascript Application

  First CORS must enabled in server

**What is cors ?**

https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS
https://spring.io/understanding/CORS
https://en.wikipedia.org/wiki/Cross-origin_resource_sharing
http://specs.openstack.org/openstack/openstack-specs/specs/cors-support.html


**Tried Methods**

https://ianunruh.com/2014/11/openstack-cors.html
https://blog.sileht.net/configuring-cors-for-gnocchi-and-keystone.html
http://enable-cors.org/server_apache.html
https://www.digitalocean.com/community/tutorials/how-to-use-apache-http-server-as-reverse-proxy-using-mod_proxy-extension
http://www.html5rocks.com/en/tutorials/cors/
https://awesometoast.com/cors/
https://gist.github.com/revolunet/6295643


**Refered Discussions :**

http://stackoverflow.com/questions/28046422/django-cors-headers-not-work/32115977#32115977
http://stackoverflow.com/questions/25232448/django-rest-framework-angular-js-preflight-options-request
http://stackoverflow.com/questions/16345273/cannot-get-cors-to-work-with-contentype-django-rest-framework
http://stackoverflow.com/questions/19743396/cors-cannot-use-wildcard-in-access-control-allow-origin-when-credentials-flag-i
http://stackoverflow.com/questions/17931158/angularjs-django-rest-framework-cors-csrf-cookie-not-showing-up-in-client
http://security.stackexchange.com/questions/43639/why-is-the-access-control-allow-origin-header-necessary
https://scheinast.eu/apache2-invalid-command-header-perhaps-misspelled-or-defined-by-a-module-not-included-in-the-server-configuration/
http://stackoverflow.com/questions/24687313/what-exactly-does-the-access-control-allow-credentials-header-do