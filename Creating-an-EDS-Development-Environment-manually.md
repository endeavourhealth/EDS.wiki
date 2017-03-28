**If you just want an EDS development environment and don't need to go through the pain of building it, then may we suggest you use our [EDS Vagrant box](https://github.com/endeavourhealth/EDS/wiki/Setting-up-an-EDS-Development-Test-Environment-using-Vagrant) instead**

This guide lists the steps involved in setting up a virtual-machine-based development environment for Endeavour Data Services. This script was used to create the initial Vagrant box image.

Once we have a reproducible build then this list will be used to create an automated provisioning system with Chef, Puppet, Ansible or some such. We may also experiment with Docker Compose to reduce the number of steps involved and standardise the setup of each component.

In the meantime, we have a Vagrant build which rapidly sets you up with a development environment. Unless you have a special reason to want to build your own dev env, then we recommend using the prebuilt Vagrant box.

# Prerequisites
* this environment should work on Windows, Mac and Linux
* you should be fairly familiar with the Linux command line
* you need Git and Vagrant installed

**these commands are initially executed in the context of your development machine (the VM host), but once you run `vagrant ssh` the commands are being executed in the context of the virtual machine guest**

# Get the EDS repository using Git

`git clone git@github.com:endeavourhealth/EDS.git`

`cd EDS`

`rm Vagrantfile` - if you're building your own DE from scratch you need to delete our Vagrantfile (which installs our prebuilt box) and replace it with one that just installs a basic Ubuntu box

# Vagrant

`vagrant init`

edit the Vagrantfile and insert these changes:

    config.vm.box = "ubuntu/xenial64"
    config.vm.network "forwarded_port", guest: 80, host: 4080
    config.vm.network "forwarded_port", guest: 8080, host: 8080

`vagrant up`

`vagrant ssh`

_(you are now executing commands in the context of the VM)_

`sudo apt update && sudo apt dist-upgrade`

`sudo apt autoremove`

`sudo apt -y install language-pack-en` #localization/i18n 

# install EDS dependencies

## **JAVA** openJDK 8 via apt
`sudo apt -y install openjdk-8-jdk`

## **APACHE MAVEN** - version in ubuntu repos was latest version anyway
`sudo apt -y install maven`

## **POSTGRESQL** 9.5 via apt
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04
`sudo apt-get -y install postgresql postgresql-contrib`

## **RABBITMQ** 3.6 from RabbitMQ repo NOT Ubuntu repos as they are out of date (3.5.7)
from https://www.rabbitmq.com/install-debian.html

`echo 'deb http://www.rabbitmq.com/debian/ testing main' |
     sudo tee /etc/apt/sources.list.d/rabbitmq.list`

`wget -O- https://www.rabbitmq.com/rabbitmq-release-signing-key.asc |
     sudo apt-key add -`

`sudo apt-get update`

`sudo apt-get install rabbitmq-server`

enable the management API

`sudo rabbitmq-plugins enable rabbitmq_management`

### **CASSANDRA** 3.5 from Apache Software Foundation
from https://www.digitalocean.com/community/tutorials/how-to-install-cassandra-and-run-a-single-node-cluster-on-ubuntu-14-04

`echo "deb http://www.apache.org/dist/cassandra/debian 22x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list`

`echo "deb-src http://www.apache.org/dist/cassandra/debian 22x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list`

add all these keys!
`gpg --keyserver pgp.mit.edu --recv-keys F758CE318D77295D`
`gpg --export --armor F758CE318D77295D | sudo apt-key add -`
`gpg --keyserver pgp.mit.edu --recv-keys 2B5C1B00`
`gpg --export --armor 2B5C1B00 | sudo apt-key add -`
`gpg --keyserver pgp.mit.edu --recv-keys 0353B12C`
`gpg --export --armor 0353B12C | sudo apt-key add -`
`gpg --keyserver pgp.mit.edu --recv-keys A278B781FE4B2BDA`
`gpg --export --armor A278B781FE4B2BDA | sudo apt-key add -`

`sudo apt-get update`
`sudo apt-get install cassandra`

## **TOMCAT 8**
https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-8-on-ubuntu-16-04

`sudo groupadd tomcat`

`sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat`

`cd /tmp`

`curl -O http://apache.mirror.anlx.net/tomcat/tomcat-8/v8.5.12/bin/apache-tomcat-8.5.12.tar.gz`

`sudo mkdir /opt/tomcat`

`sudo tar xzvf apache-tomcat-8*tar.gz -C /opt/tomcat --strip-components=1`

`sudo chgrp -R tomcat /opt/tomcat`

`sudo chmod -R g+r conf`

`sudo chmod g+x conf`

`sudo chown -R tomcat webapps/ work/ temp/ logs/ conf/`

check JAVA_HOME path
`sudo update-java-alternatives -l`

### create service

`sudo nano /etc/systemd/system/tomcat.service`
paste in (amend JAVA_HOME if required based on previous command)

`Ctrl-O` (save)

`Ctrl-X` (exit)

`sudo systemctl daemon-reload`

`sudo systemctl start tomcat`

`sudo systemctl status tomcat` #check

check Tomcat is up by visiting localhost:8080 on the host machine.

Note that because of the Vagrantfile setup, localhost:8080 (on the host machine) is port-forwarded to the guest's localhost:8080, so you can develop on your host machine using the editor/IDE and browser tools you're used to, but the server remains on the VM, sandboxed from your local machine.

### remove all the apps in /opt/tomcat/webapps
`rm -rf /opt/tomcat/webapps/*`

## install nodejs (long term support version) via NVM

`curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.1/install.sh | bash`

`export NVM_DIR="$HOME/.nvm"`

`[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm`

`nvm ls-remote (if required to find out which is current LTS)`

`nvm install 6.10.1 (in this case 6.10.1 was the current latest LTS version)`

## build the EDS applications!!
`cd /vagrant` (this dir /vagrant/ is shared outside the vm as the repo directory you called `vagrant up` from - Vagrant synchronises them for you)

`mvn clean package`

## move the generated .war files to tomcat's webapp directory

`sudo cp src/eds-ui/target/eds-ui-1.0-SNAPSHOT.war /opt/tomcat/webapps/ROOT.war`

`sudo cp src/eds-messaging-api/target/eds-messaging-api-1.0-SNAPSHOT.war /opt/tomcat/webapps/messaging.war`

# copy keycloak .jars to /opt/tomcat/lib

**TODO** we need a URL where these jars can be downloaded from (?can they be checked into Git with everything else? - is there private / proprietary information in them?)

**TODO** copy command from wherever these jars end up to /opt/tomcat/lib

## run db setup scripts in Postgres
**TODO** - this section, more than any other, needs automation!!

`sudo -u postgres psql`

at the `postgres=#` prompt, use the following commands to create the tables:

config

`\i /vagrant/src/database/sql/config/schema/create_database.sql`

`\i /vagrant/src/database/sql/config/schema/create_schema.sql`

eds

`\i /vagrant/src/database/sql/eds/schema/create_database.sql`

`\i /vagrant/src/database/sql/eds/schema/create_tables.sql`

logback

`\i /vagrant/src/database/sql/logback/schema/create_database.sql`

`\i /vagrant/src/database/sql/logback/schema/create_schema.sql`

reference

`\i /vagrant/src/database/sql/reference/schema/create_database.sql`

`\i /vagrant/src/database/sql/reference/schema/create_tables.sql`

transform

`\i /vagrant/src/database/sql/transform/schema/create_database.sql`

`\i /vagrant/src/database/sql/transform/schema/create_tables.sql`

`\i /vagrant/src/database/sql/config/eds_ui_config.sql`

`\i /vagrant/src/database/sql/config/enterprise_config.sql`

`\i /vagrant/src/database/sql/config/global_config.sql`

`\i /vagrant/src/database/sql/config/hl7receiver_config.sql`

`\i /vagrant/src/database/sql/config/messaging_api_config.sql`

`\i /vagrant/src/database/sql/config/patient_explorer_config.sql`

`\i /vagrant/src/database/sql/config/queuereader_config.sql`

`\i /vagrant/src/database/sql/config/sftpreader_config.sql`

# Other
connecting to the postgres DB from a GUI client in the host 
http://www.bentedder.com/use-pgadmin-access-postgres-database-within-vagrant-box/

# Packaging with Vagrant
sudo apt-get clean
sudo dd if=/dev/zero of=/EMPTY bs=1M
sudo rm -f /EMPTY
cat /dev/null > ~/.bash_history && history -c && exit
vagrant package --output <box name>

# things to have checked and harmonised with the production env
config of tomcat
permissions in /opt/tomcat