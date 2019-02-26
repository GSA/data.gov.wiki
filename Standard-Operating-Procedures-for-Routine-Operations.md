Environment Login Details:

Note: First of all make sure you have authority to access Servers

**Login to Horizon GSA box**

1. Go to [https://horizon.gsa.gov/](https://horizon.gsa.gov/) and either get a VMWare Client or login through web interface
2. You need to use your secure auth username and password
3. For your next response code youll need GSA Security Token. You will have to go through the 2-Factor Auth System from [http://otp.gsa.gov/](http://otp.gsa.gov/) or [https://secureauth.gsa.gov/secureauth14/](https://secureauth.gsa.gov/secureauth14/)
4. You'll get a one time token for 2FA

1. Use that as your Next Response Code and you should be in!

**Requirements:**

1. Once you are in Horizon GSA box, you need to download putty or similar terminal interface to connect to other boxes.
2. Also, make sure you have your keygen ppk file ready in order to login to remote boxes

**Login into BSP Dev Jumpbox**

1. Login into BSP Jumpbox with **datagov-jump1d.dev-ocsit.bsp.gsa.gov** hostname and your .ppk file as the password in putty.
2. Once logged in, make sure you have multi-factor authenticator installed. Just follow the following guide's **Step 1 :** [**click here**](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-ubuntu-16-04)
3. Now you have full access to BSP Dev box

[Example] Cloning, Creating a branch and creating a new composer.lock file to deploy

1. In Local Machine(cloning and creating branch):
  1. Cloning:
    1. git clone _git@github.com:GSA/datagov-wp-boilerplate.git_
    2. cd _datagov-wp-boilerplate/_
  2. Creating a branch:
    1. git checkout -b _developanup_
    2. git branch (or git status)
  3. Creating a composer.lock file with updates
    1. sudo composer install
    2. sudo composer update
    3. git status - this will show that the new composer.lock file is created
  4. Staging and Committing
    1. git add .
    2. git commit -m &quot;_latest data.gov_&quot;
    3. git push origin _developanup_
    4. Make sure you merge with master if we need to deploy to prod
2. In BSP Jumpbox
  1. sudo su
  2. cd ~/catalog-deploy/ansible
  3. ansible-playbook datagov-web.yml -i inventories/staging/hosts —tags=deploy —limit wordpress-web -e project\_git\_version= **developanup** -e project\_git\_repo=mygithubrepo

If you want to run with your data-deploy code/configuration, clone your repo to local, cd into datagov-deploy/ansible folder and then run your ansible playbook code

Connecting to Data.gov WordPress web1 or web2 instances

After you login to BSP Jumpbox, ssh into either

1. wordpress-web1d.dev-ocsit.bsp.gsa.gov
2. wordpress-web2d.dev-ocsit.bsp.gsa.gov

using .pem file located inside /home/ **\&lt;username\&gt;** /.ssh

ssh -i keyfile.pem **\&lt;username\&gt;** [@wordpress-web1d.dev-ocsit.bsp.gsa.gov](mailto:ubuntu@wordpress-web1d.dev-ocsit.bsp.gsa.gov)

For errors like Service not available or cannot connect you can use CURL and tail -f to find the error

1. Open two terminals and connect to the box using ssh like above
2. On one terminal point to nginx log folder (var/log/nginx) and type tail -f error.log
3. On one terminal type curl -k wordpress-web1d.dev-ocsit.bsp.gsa.gov
4. You should now see error on the terminal with log



Some useful Wordpress CLI Commands

1. wp plugin list
2. wp plugin activate pluginName

Some useful database commands

1. mysql -u username -p database\_name \&lt; file.sql

Updating Labs/Dashboard Pre-Approved Admins through Ansible Vault

1. Navigate to [https://github.com/GSA/datagov-deploy/blob/master/ansible/inventories/production/group\_vars/all/vault.yml](https://github.com/GSA/datagov-deploy/blob/master/ansible/inventories/production/group_vars/all/vault.yml)
2. ansible-vault edit vault.yml --ask-vault-password
3. ~/ansible-secret.txt {copy from dev or prod jumpbox}
4. update vault\_codeigniter\_pre\_approved\_admins

Provisioning Celery Workers (Archiver/QA Extensions)

1. Run ansible playbook on catalog-harvester[3:6]p.prod-ocsit.bsp.gsa.gov usage=qa\_worker
2. Ssh into one of harvester3-6
3. If tag &quot;db&quot; not part of playbook, you may need to initialize report, archiver and qa tables
  1. ckan --plugin=ckanext-report report initdb
  2. ckan --plugin=ckanext-archiver archiver init
  3. ckan --plugin=ckanext-qa qa init
4. Command---\&gt; sudo su
5. Command---\&gt; . /usr/lib/ckan/bin/activate
6. Command---\&gt; screen
7. Here is a list of commands to queue archiver and qa into redis paster --plugin=ckanext-archiver archiver update [name/id] --queue=priority -c /etc/ckan/production.ini
  1.
    1. Queues a specific package into priority queue
  2. paster --plugin=ckanext-archiver archiver update-max --queue=bulk -c /etc/ckan/production.ini
    1. This command will queue 1000 datasets at a time and put queued datasets into an archiver\_checklist table.
    2. Run this command if you want to queue ALL datasets
8. Ssh into each of (harvesters 3-6)
9. make sure celery workers are up Command---\&gt; supervisorctl status
10. make sure celery workers are logging Command---\&gt; tail -f /var/log/celeryd2.log
11. If restart needed, Command---\&gt; supervisorctl restart [name]
12. Make sure system mem check log is up and running Command---\&gt; tail -f /var/log/celery-mem-check.log

Provisioning GA-Report Extension

1. Run ansible playbook on all catalog web instances
2. If tag &quot;db&quot; not part of playbook, you may need to initialize ga-report tables
  1. ckan --plugin=ckanext-ga-report initdb
3. Ssh into any web instance
4. Command---\&gt; sudo su
5. Command---\&gt; . /usr/lib/ckan/bin/activate
6. Command---\&gt; cd /usr/lib/ckan/src/ckanext-ga-report
7. GA-data needs to be downloaded
8. Here is a list of current commands:
  1. paster loadanalytics latest --config=/etc/ckan/production.ini
    1. This loads the latest GA data of current month
  2. paster loadanalytics year {2017} --config=/etc/ckan/production.ini
    1. This loads GA data from current year
      1. However, the token\_dat used by GA usually expires before the whole year is downloaded
  3. paster loadanalytics year-step {2017} --config=/etc/ckan/production.ini
    1. This loads GA data for the year, month by month, but before each month, a command prompt asks you if you want to download data for that month or skip
  4. paster loadanalytics {2017-05} --config=/etc/ckan/production.ini
    1. Downloads GA data for specific month of year
  5. paster loadanalytics year-month {2017} {5} --config=/etc/ckan/production.ini
    1. Downloads GA data starting at that month of year to end of year

Monitoring Solr instances while Archiver/Celery Workers are running

1. ssh into prod-ocsit.bsp.gsa.gov and datagovsolr2p.prod-ocsit.bsp.gsa.gov
2. Command---\&gt; top     (To check cpu and memory)
3. If cpu usage is very high over 100% for a tomcat process, it is likely Celery workers are overloading tomcat server
  1. We point celery workers from harvester3-6 to solr1-2 slave
  2. Currently harvester 3,4 point to solr1 and harvesters 5,6 point to solr2
4. If one of the solr servers cpu usage is too high, ssh into corresponding harvester instances
5. Command---\&gt; sudo su, supervisorctl status
6. Command---\&gt; supervisorctl stop all
7. Back in corresponding solr slave instance, Command---\&gt; service tomcat6 restart
8. Command---\&gt; top  (Verify cpu usage is down)
9. Back in corresponding harvester instances, restart celery workers Command---\&gt; supervisorctl restart [NAME], but less than before
10. Monitor solr cpu with top
11. Corresponding catalog-web instances may need Command---\&gt; service apache2 restart
  1. Currently catalogb-web[1:2]p.prod-ocsit.bsp.gsa.gov point to datagovsolr2p.prod-ocsit.bsp.gsa.gov
  2. Currently catalog-web[1:2]p.prod-ocsit.bsp.gsa.gov point to datagovsolr1p.prod-ocsit.bsp.gsa.gov

Procedure when Solr down, or replication issues

Procedure when an Instance in BSP goes down

1. Open a Service Now incident ticket with BSP team with the list servers that need to either restarted or relaunched.  (Try restart first and then relaunch)
2. When relaunched, the corresponding ansible playbook need to be run to provision the instance, more details can be found here - [https://github.com/GSA/datagov-deploy](https://github.com/GSA/datagov-deploy)
3.

CloudFront Clear Cache Procedure

1. Add details on clearing the caches in CloudFront

Common Harvesting Troubleshooting Tip

1. To harvest a harvest source through web interface
  1. Login with admin privileges
  2. Go to catalog.data.gov/harvest
  3. Click the harvest source
  4. Click Admin
  5. Click Reharvest
  6. Web UI harvest admin should display &quot;new&quot;
2. Description of backend harvesting
  1. harvest-run cron runs every 3 minutes and will pick up latest harvest jobs
  2. Web UI harvest admin page should display &quot;running&quot;
  3. Harvest-run sends harvest\_job to harvest-gather
  4. If gather stage is successful, harvest-gather sends harvest job to harvest-fetch
  5. When harvesting is complete, Web UI harvest admin should display &quot;Finished&quot;
    1. Will also display number of datasets &quot;added&quot;, &quot;errors&quot;, &quot;updated&quot;, or &quot;deleted&quot;
3. Common issues
  1. If the Web UI harvest admin only displays &quot;new&quot; without updates
    1. You will need to make sure the cron job is running
      1. ssh into harvester1
      2. vim into /etc/cron.d/ckan
      3. Make sure cron job is not commented out
  2. Make sure to check all the logs: harvester\_run.log, gather-consumer.log, fetch-consumer.log. These logs are located in /var/log/
    1. These logs will allow you to see where and when the job fails
      1. If you see a redis or solr error
        1. You will have to make sure the redis and solr is properly configured in /etc/ckan/production.ini
        2. Or test these connections
4. There is also a cron job that runs every hour to monitor fetch-consumer.log and fetch-consumer.log for common errors and send emails

Metrics Page / Full History Page Update Process

1. Two repositories responsible for Metrics Page:
  1. [https://github.com/GSA/data.gov](https://github.com/GSA/data.gov)
  2. [https://github.com/GSA/metric-count](https://github.com/GSA/metric-count)
2. Metric Count is a cron job that is responsible for downloading dataset counts for federal and non-federal organizations from CKAN once a day
  1. There are 4 main files that are responsible for downloading
    1. [metric-count](https://github.com/GSA/metric-count)/Classes/class.php
    2. [metric-count](https://github.com/GSA/metric-count)/Classes/class.php
    3. [metric-count](https://github.com/GSA/metric-count)/Classes/class.php
    4. [metric-count](https://github.com/GSA/metric-count)/Classes/class.php
3. The two template files you have to manage are:
  1. [roots-nextdatagov](https://github.com/GSA/data.gov/tree/master/roots-nextdatagov)/[templates](https://github.com/GSA/data.gov/tree/master/roots-nextdatagov/templates)/content-agency-participation.php
  2. [roots-nextdatagov](https://github.com/GSA/data.gov/tree/master/roots-nextdatagov)/[templates](https://github.com/GSA/data.gov/tree/master/roots-nextdatagov/templates)/content-metrics-per-month-full.php

Open Gov Page Update Process

Tagging Datasets for Topics

Other related documentation references