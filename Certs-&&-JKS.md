### Generate JKS cert
1. `openssl pkcs12 -export -name councilbox -in councilbox.crt -inkey councilbox.key -out p12keystore.p12`
2. `keytool -importkeystore -destkeystore councilbox.jks -srckeystore p12keystore.p12 -srcstoretype pkcs12 -alias councilbox`