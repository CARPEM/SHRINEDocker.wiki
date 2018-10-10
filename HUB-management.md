# During installation
In the secret.txt set IS_HUB to true

# Post installation settings
## Enter into the shrine container
```bash
sudo docker-compose exec shrine /bin/bash
```
## Create a new certification certificate
execute from /opt/shrine
```bash
/usr/lib/ssl/misc/CA.pl -newca
```
Answer all the asked questions

## Copy /opt/shrine/demoCa/cacert.pem /opt/cert/shrine-hub-ca.crt 
```bash
cp /opt/shrine/demoCa/cacert.pem /opt/cert/shrine-hub-ca.crt 
```

## Sign your own csr
Your csr is named <your_host_name>.csr
execute from /opt/shrine
```bash
./sign-cert.sh <your-host-name> #without .csr!!!!
```
Respond to asked questions

## Import your signed certificate and your hub-ca (ca for certification authority
execute from /opt/shrine
```bash
./import-cert.sh 
```

# Signing a csr
## Copy csr and <host-to-sign>_HTTPS.crt into SHRINEDocker/shrine/cert/

## Enter into the shrine container
```bash
sudo docker-compose exec shrine /bin/bash
```
## sign the csr
execute from /opt/shrine
```bash
./sign-cert.sh <host-name-to-sign> #correspond to file in /opt/cert/<host-to-sign>.csr
```

The resulting signed certificate is availabe with the shrine-hub-ca.crt at /opt/cert/<host-to-sign>-signed.csr, they are available outside the container at SHRINEDocker/shrine/cert/

Send these two crt files back to the node adminitrator