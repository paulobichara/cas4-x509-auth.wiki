Basically, we're gonna follow the same steps of tomcat key and certificate generation.

First, let's create our client user key:

**`openssl genrsa -out client.key 2048`**

Again, if you want to protect it with a password, just do as follows:

**`openssl genrsa -out client.key 2048 -des3`**

Then, let's generate our certificate signing request (csr):

**`openssl req -new -key client.key -out client.csr`**

Now, we're gonna generate client's certificate signed by our CA:

**`openssl x509 -req -in client.csr -CA rootCA.pem -CAkey rootCA.key -CAcreateserial -out client.crt -days 500`**

Finally, we have to generate (to be continued...)


**IMPORTANT** - Unlike tomcat's certificate, in our client certificate we should provide the client name as CN (common name) instead of some FQDN. This CN will be used as (at least part of) the client credential id.
