### 4.1 - Trusting our private CA

In section 1 of this tutorial, you saw that root CA's certificates are always self-signed. Trusted root CA's certificates must be added to all browsers trusted certificates bundle in order to trust in all certificates signed by it. In our case, we're gonna manually add our root CA certificate to Chrome's "truststore" (but you can easily reproduce this configuration in other browsers).

* Open a new Google Chrome tab and paste **chrome://settings/search#certificates**

![Chrome settings filtering](https://lh3.googleusercontent.com/D64DLRbebp5l0W-KCFTEcVYkFIdpI9WC3MGRi3aBk_7W3iM9XmjL_uZeJNeRmfAo7reiCg=w1894-h825)

* Click in **Manage Certificates** and go to tab **Authorities**

![Manage Certificates - Authorities](https://lh4.googleusercontent.com/k9cIa1Rn1bs5HZcSakVXfGvuU5Qw9BUNKTa0WH-jT961ZbDlyEinRlmr-e1VrueRwCQsFg=w1894-h638)

* Now, just click in **Import** and specify the path to rootCA.pem file.


(to be continued..)