This page explains how to create a valid Java keystore (JKS) for usage with **OpenPeppol SMP**.
This is surely not the only way, but one that worked for me.

The following prerequisites must be fulfilled to create the certificate:
* Install the necessary tool (see below)
* Install JDK 8 latest (for `keytool`)
* You received the Peppol certificates (pilot and or production, AP and/or SMP).

## Peppol PKI v3 (starting 2018)

### UI version

1. Ensure Java 1.8 or later is installed
1. Download KeyStore Explorer - see https://keystore-explorer.org/
1. Open your existing Peppol SMP certificate in KeyStore Explorer
1. Double click on the single entry (alias) and verify, that the "Certificate Hierarchy" contains a tree of 2 certificates. If your certificates does not contain a hierarchy of 2, *don't* follow this guide.
![Certificate Hierarchy of 2](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-cert-chain2.png)
1. What you now need is the matching OpenPeppol ROOT certificates. Either go to https://openpeppol.atlassian.net/wiki/spaces/OPMA/pages/193069072/Introduction+to+the+revised+PKI+Certificate+infrastructure+and+issuing+process#IntroductiontotherevisedPKICertificateinfrastructureandissuingprocess-Requirements and download it from there or directly take [truststore_test_v3_root.pem](https://raw.githubusercontent.com/wiki/phax/phoss-smp/cert/truststore_test_v3.pem) (for Test SMP) or [truststore_prod_v3_root.pem](https://raw.githubusercontent.com/wiki/phax/phoss-smp/cert/truststore_prod_v3_root.pem) (for production SMP).
1. Now right click on the alias, and choose "Append certificate" (you should be asked for the password of the key):
![Append certificate](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-cert-append.png)
1. Now choose the matching OpenPeppol ROOT certificate downloaded in a previous step
1. Now verify, that you have a certificate hierarchy of 3:
![Certificate Hierarchy of 3](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-cert-chain3.png)
1. Ensure to save the keystore and you should be good to go

### Commandline version

Steps to perform (tested on Windows 7 and Windows 10):
1. Install OpenSSL latest - see e.g. https://wiki.openssl.org/index.php/Binaries
1. Install JDK 1.8 or newer (for `keytool`)
1. Copy all relevant OpenPeppol root certificates into a single file called "truststore_xxx.pem"  (simply copy pasting in the text editor, one after the other). One for pilot, one for production. Order: ROOT certificate first, than SMP certificate. You may also download them from here: [truststore_test_v3.pem](https://raw.githubusercontent.com/wiki/phax/phoss-smp/cert/truststore_test_v3.pem) or [truststore_prod_v3.pem](https://raw.githubusercontent.com/wiki/phax/phoss-smp/cert/truststore_prod_v3.pem). Than copy the matching file into the directory where the certificate resides. Note: the term "pilot" in the old PKI was changed to "test" in the new PKI.
1. Perform steps as described in the Enrollment mail. Don't forget the enrollment code you should have received via SMS.
1. When exporting the certificates from your browser, the following text assumes you are using the password `passwd` (it is used in the examples below).
1. Export the private key from the p12 file: 
    * SMP Test: `openssl pkcs12 -in smp-test.p12 -passin pass:passwd -nocerts -out smp-test.key -passout pass:passwd`  
    * SMP Production: `openssl pkcs12 -in smp-prod.p12 -passin pass:passwd -nocerts -out smp-prod.key -passout pass:passwd`  
1. Export the public certificate from the p12 file: 
    * SMP Test: `openssl pkcs12 -in smp-test.p12 -passin pass:passwd -clcerts -nokeys -out smp-test.cer`  
    * SMP Production: `openssl pkcs12 -in smp-prod.p12 -passin pass:passwd -clcerts -nokeys -out smp-prod.cer`  
1. Combine CER (public part) and KEY (private part) into a single PKCS12 keystore using the full chain. This steps requires the truststore files from step 1 (see above). When asked for the key password, use the one from step 4 (`passwd` if you copy pasted the command).
    * SMP Test: `openssl pkcs12 -export -in smp-test.cer -inkey smp-test.key -out smp-test-complete.p12 -name smp-test -passout pass:passwd -certfile truststore_test_v3.pem`
    * SMP Production: `openssl pkcs12 -export -in smp-prod.cer -inkey smp-prod.key -out smp-prod-complete.p12 -name smp-prod -passout pass:passwd -certfile truststore_prod_v3.pem`
    * The outcome of this step are the files `smp-test-complete.p12` with alias `smp-test` and `smp-prod-complete.p12` with alias `smp-prod`.
1. Convert the PKCS12 keystores to JKS keystores. I'm using the application `keytool` that is part of the Java JDK (not in JRE!) - again with the password  `passwd`:
    * SMP Pilot: `"%java_home%\bin\keytool" -importkeystore -srckeystore smp-test-complete.p12 -srcstoretype PKCS12 -srcstorepass passwd -alias smp-test -destkeystore smp-test.jks -deststorepass passwd -destkeypass passwd`
    * SMP Production: `"%java_home%\bin\keytool" -importkeystore -srckeystore smp-prod-complete.p12 -srcstoretype PKCS12 -srcstorepass passwd -alias smp-prod -destkeystore smp-prod.jks -deststorepass passwd -destkeypass passwd`
    * The outcome of this step are the files `smp-test.jks` and `smp-prod.jks`.
    * Note: this step is optional. phoss SMP also supports PKCS12 based keystores and truststores. The respective `.type` setting must however be `PKCS12` compared to `JKS` for JKS keystores.
1. Done! Now place the keystore in correct place as outlined in [[Configuration]]

## Peppol PKI v2 (<= 2018)

Steps to perform (tested on Windows 7):
  1. Copy all relevant OpenPeppol root certificates into a single file called "truststore_xxx.pem"  (simply copy pasting in the text editor, one after the other). One for pilot, one for production. Order: ROOT certificate first, than SMP certificate. You may also download them from here: [truststore_pilot.pem](https://raw.githubusercontent.com/wiki/phax/phoss-smp/cert/truststore_pilot.pem) (PKI V2) or  [truststore_prod.pem](https://raw.githubusercontent.com/wiki/phax/phoss-smp/cert/truststore_prod.pem) (PKI V2). Than copy the matching file into the directory where the certificate resides.
  
  2. Perform steps as described in the PDF (CSR + digital ID retrieval)
  
  3. Extract the certificate from the digital ID (everything including `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----`) and store it as "xxx.cer" file (where xxx is either `smp.pilot` or `smp.prod` in the following examples). Afterwards please ensure that `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` are both in a separate line and that no content is in the same line! 
  
  4. Combine CER (public part) and KEY (private part) into a single PKCS12 keystore, using the password `passwd` (this password is used in the examples below). This steps requires the truststore files from step 1 (see above)!
      * SMP Pilot: `openssl pkcs12 -export -in smp.pilot.cer -inkey smp.pilot.key -out smp.pilot.p12 -name smp.pilot -passout pass:passwd -certfile truststore_pilot.pem`
    
      * SMP Production: `openssl pkcs12 -export -in smp.prod.cer -inkey smp.prod.key -out smp.prod.p12 -name smp.prod -passout pass:passwd -certfile truststore_prod.pem`
    
      * The outcome of this step are the files `smp.pilot.p12` and `smp.prod.p12`.

  5. Convert the PKCS12 keystores to JKS keystores. I'm using the application `keytool` that is part of the Java JDK (not in JRE!) - again with the password  `passwd`:
      * SMP Pilot: `"%java_home%\bin\keytool" -importkeystore -srckeystore smp.pilot.p12 -srcstoretype PKCS12 -srcstorepass passwd -alias smp.pilot -destkeystore smp.pilot.jks -deststorepass passwd -destkeypass passwd`
      * SMP Production: `"%java_home%\bin\keytool" -importkeystore -srckeystore smp.prod.p12 -srcstoretype PKCS12 -srcstorepass passwd -alias smp.prod -destkeystore smp.prod.jks -deststorepass passwd -destkeypass passwd`
      * The outcome of this step are the files `smp.pilot.jks` and `smp.prod.jks`.
      
  6. Done! Now place the keystore in correct place as outlined in [[Configuration]]

For certificate viewing and analysis I recommend using **[Portecle](http://portecle.sourceforge.net/)** - also OSS.

*Note*: this procedure can be repeated for the AccessPoint certificates as well
