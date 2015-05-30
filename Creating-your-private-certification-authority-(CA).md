First we have to create our root CA key.

**`openssl genrsa -out rootCA.key 2048`**




If you want to protect it with a password, just do as follows:

**`openssl genrsa -out rootCA.key 2048 -des3`**




Then we're going to create our self-signed root CA certificate:

**`openssl req -x509 -new -nodes -key rootCA.key -days 1024 -out rootCA.pem`**






And... that's it!