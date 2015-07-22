### 2.1 - Download & Install

First, [download](https://tomcat.apache.org/download-80.cgi) Apache Tomcat 8 and install it in some directory you want.

From now on, I'm gonna refer at your Tomcat installation directory as $CATALINA_HOME.

### 2.2 - Creating Tomcat Key and Certificate

Now, we're going to create our certificate and key for out tomcat SSL connector. **Notice** that the CA that signs Tomcat certificate and the CA that will sign the authentication clients certificates **can be different entities**. For simplification purposes, I've used the same for all certificates involved in this configuration.

Now, let's create out Tomcat key:

**`openssl genrsa -out tomcat.key 2048`**

Again, if you want to protect it with a password, just do as follows:

**`openssl genrsa -out tomcat.key 2048 -des3`**

Then, let's generate our certificate signing request:

**`openssl req -new -key tomcat.key -out tomcat.csr`**

Finally, we're gonna generate Tomcat's certificate signed by our CA:

**`openssl x509 -req -in tomcat.csr -CA rootCA.pem -CAkey rootCA.key -CAcreateserial -out tomcat.crt -days 500`**

**IMPORTANT** - In this step, you should provide your server (or your machine, if you're running it locally) FQDN as your certificate CN. e.g. If you want to access your tomcat instance through URL **https://hostname:8443/**, you should provide "**hostname**" (without quotes) as your tomcat certificate CN. By default, I've set tomcat certificate CN as localhost, but I'm gonna show how to configure it differently in the next steps.

### 2.3 - Generating Tomcat Keystore

For the ones that want to use JSSE implementation of SSL, Tomcat supports PKCS11, PKCS12 e JKS formats and I'm gonna show how to generate the last two formats.

If you want to generate a PKCS12 file from our key and certificate generated in the previous step, do as follows:

**`openssl pkcs12 -export -in tomcat.crt -inkey tomcat.key -out tomcat.p12 -name tomcat -CAfile rootCA.pem -caname rootCA -chain`**

Now, if you want to generate a JKS file from PKCS12 file, do as follows:

**`$JAVA_HOME/bin/keytool -importkeystore -srckeystore tomcat.p12 -srcstoretype pkcs12 -srcalias tomcat -destkeystore tomcat.jks -deststoretype jks -deststorepass [STOREPASS] -destalias tomcat`**


### 2.4 - Generating Tomcat Truststore

If you want that Tomcat also authenticates client X509 certificates (and at least I want that :-)), you're going to have to make it trust in our private CA. To achieve that, we can create a JKS truststore file and add CA certificate to it.

**`$JAVA_HOME/bin/keytool -import -file rootCA.pem -alias rootCA -keystore cacerts.jks`**


### 2.5 - Configuring Tomcat SSL Connector

Create a folder for your keystore and truststore and move your files to it:

**`mkdir $CATALINA_HOME/ssl`**

**`mv tomcat.jks cacerts.jks $CATALINE_HOME/ssl/`**


Now add you connector to $CATALINA_HOME/conf/server.xml

	<Connector
		protocol="org.apache.coyote.http11.Http11NioProtocol"
		port="8443" maxThreads="200"
		scheme="https" secure="true" SSLEnabled="true"
		keystoreFile="ssl/tomcat.jks" keystorePass="[STOREPASS]"
		truststoreFile="ssl/cacerts.jks" truststorePass="[TRUSTPASS]"
		clientAuth="want" sslProtocol="TLS"/>


Finally, we have a configured Tomcat 8 with SSL and optional support to TLS client authentication!