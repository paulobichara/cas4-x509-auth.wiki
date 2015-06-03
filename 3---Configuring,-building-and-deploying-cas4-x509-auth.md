### 3.1 - Configuring your environment

After cloning cas4-x509-auth repo, you have to follow these simple steps to make required configuration:

* Create /etc/cas directory and put cas.properties and log4j.xml files in it

**`sudo mkdir /etc/cas && sudo cp cas4-x509-auth/etc/* /etc/cas`**

* Create cas log directory configured in log4j.xml

**`sudo mkdir /var/log/cas`**

* Set the ownership of these directories to the user that will run Tomcat instance (if you're gonna run Tomcat as root, this step is not needed, but this practice is highly discouraged as it is a security flaw by definition)

**`sudo chown -R [NEW_USER_OWNER] /etc/cas && sudo chown -R [NEW_USER_OWNER] /var/log/cas`**

* Open **/etc/cas/cas.properties** and change **server.name** and **host.name** properties to reflect your environment.

### 3.2 - Building and deploying

Building cas4-x509-auth is as trivial as:

**`mvn clean install`**  

To deploy cas4-x509-auth, you just need to copy cas.war from target folder to Tomcat's webapps folder:

**`cp cas4-x509-auth/target/cas/war $CATALINA_HOME/webapps`**