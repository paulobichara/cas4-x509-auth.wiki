### 5.1 - Trusting our private CA

In section 1 of this tutorial, you saw that root CA's certificates are always self-signed. Trusted root CA's certificates must be added to all browsers trusted certificates bundle in order to trust in all certificates signed by it. In our case, we're gonna manually add our root CA certificate to Chrome's "truststore" (but you can easily reproduce this configuration in other browsers).

* Open a new Google Chrome tab and paste **chrome://settings/search#certificates**

* Click in **Manage Certificates** and go to tab **Authorities**

* Now, just click in **Import** and specify the path to rootCA.pem file.

Now, we're gonna import the PKCS12 file containing out client's identity

* Select the tab **Your Certificates**

* Click in Import and select the client.p12 file

Finally, you just need to access CAS login page (https://[HOSTNAME]:8443/cas/login). Google Chrome will ask if you want to use your client certificate as your identification. Just confirm and you should be redirected to a page indicating that you're authenticated.