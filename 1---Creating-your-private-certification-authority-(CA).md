First we have to create our root CA key.

**`openssl genrsa -out rootCA.key 2048`**




If you want to protect it with a password, just do as follows:

**`openssl genrsa -out rootCA.key 2048 -des3`**




Then we're going to create our self-signed root CA certificate:

**`openssl req -x509 -new -nodes -key rootCA.key -days 1024 -out rootCA.pem`**


NOTICE: The information provided in CA certificate creation will be used to filter trusted issuers in your x509 authentication handler. In this project I've configured my CA CN (common name) as "My Root CA" (without quotes). If you don't want to change the trusted issuers regex in deployerConfigContext.xml, setup you CA certificate with "My Root CA" common name.



And... that's it!