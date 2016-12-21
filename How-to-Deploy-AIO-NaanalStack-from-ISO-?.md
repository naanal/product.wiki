### Prerequisite

* 8GB RAM
* 2 CPU CORE (In case of virtual machine make sure Intel VT is enabled)
* 2 Network Interface (Make sure cable is plugged in both interface)

### Step 1: ISO Installtion

_**Duration: 20 to 30 mins**_

* Load the ISO, Choose Language.
* Click Install NaanalStack AIO.
* Next, You have to choose Primary Interface.
![Choosing Interface](https://github.com/naanal/reference/blob/master/images/1_Network.png)
* Finally, Enter the available static IP in your Network
![IP Address](https://github.com/naanal/reference/blob/master/images/2_IP.png)
* That's it. Skip others as it is.

> It takes large time in finishing installation screen. Have patient.

### Step 2: Pre Configurations
***


_**Duration: 5 mins**_

* Login as naanal/naanal
* switch into root user
* Navigate to `/home/scripts`

![Scrips](https://github.com/naanal/reference/blob/master/images/3_scripts.png)

**Run `./1_pre-configure.sh`**

1. Host Name : ubuntu (Don't use any other names)
2. Enter Primary and Secondary Interfaces
3. It Shows your gateway and IP. Press 1 to confirm

Result Looks Like Below:

![Result](https://github.com/naanal/reference/blob/master/images/4_PreConfiguration.png)

> Dashboard is available at your IP. But You couldn't log in now.

**Run `./2_pre-checks.sh`**

![PreChecks](https://github.com/naanal/reference/blob/master/images/5_PreChecks.png)

Make  Sure Prechecks will passed

### Step 3: Deployment
***


_**Duration: 15 to 20 mins**_

**Run `./3_deploy.sh`**

Your deployment will be started.

![](https://github.com/naanal/reference/blob/master/images/6_Deployement.png)

While It finished, you can login into your dashboard

### Step 4: Post Deployment
***


_**Duration: 5 mins**_

**Run `./4_post-deploy.sh`**

1. `source /etc/kolla/admin-openrc.sh`
1. It asks external network configuration
2. Cirros Image is added to glance

![post-deploy](https://github.com/naanal/reference/blob/master/images/7_post-deploy.png)



### Step 5: Import Monitoring Template
***


_**Duration: 1 mins**_

1. Go to port 3000. For Example, 192.168.30.130:3000
2. Login in as admin/admin
3. Add Influxdb in datastore sections.
     * Type: Influxdb
     * Url: YourIp:8086
     * Access: Direct
     * Database: telegraf
   Thats all Save it.
4. Import the json templates. (Link Provided Below)

![](https://github.com/naanal/reference/blob/master/images/8_Monitoring.png)

5. You Can Also add Alert Notifications
***

Dashboards Ports:

* Naanalstack Dashboard - 80
* OPenstack Dashboard -  8001
* Grafana - 3000
* Chronograf - 8888

Monitoring Templates:

* [Docker template](https://drive.google.com/file/d/0BzK7h-AXtpjNVWZfeThvQVVkT1U/view?usp=sharing)
* [Host Template](https://drive.google.com/file/d/0BzK7h-AXtpjNSTZKMm5vUm5kWnM/view?usp=sharing)

Download and Import above templates in grafana