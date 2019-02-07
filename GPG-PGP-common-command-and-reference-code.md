# list all public keys

gpg --list-keys

# list all security keys ring
gpg --list-secret-keys

# Encrypt
gpg --output doc.gpg --encrypt --recipient blake@cyb.org doc

# Decrypt
gpg --output decrypt_fan --decrypt en_doc.gpg

#Decrypt using batch
echo '$up3rN0v@' | gpg --passphrase-fd 0 --output result.xml --decrypt fund.gpg

# export private key
gpg --export-secret-keys -a "supernova" > my_private_key.asc

# export public key
gpg --export -a "supernova" > my_public_key.asc

#import public or Private keys
$ gpg --import my_private_key.asc
$ gpg --import my_public_key.asc

gpg --allow-secret-key-import --import private.key

#delete private key from keyring	
gpg --delete-secret-key "User Name"

#delete public key from keyring
gpg --delete-key "User Name"

# Some web site:
1. GPG encrypt/decrypt sample code:
  http://grepcode.com/file/repo1.maven.org/maven2/org.bouncycastle/bcpg-jdk16/1.46/org/bouncycastle/openpgp/examples/KeyBasedFileProcessor.java?av=f

2. GPG command manual
  https://www.gnupg.org/documentation/manpage.html

3. Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files 8 Download
  http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html
  
4. Some GPG command sample
  http://irtfweb.ifa.hawaii.edu/~lockhart/gpg/

5. Decrypt/Encrypt pgp file with signature sample code:
  [https://www.programcreek.com/java-api-examples/?code=neopeak/brownsocks-payments-enets/brownsocks-payments-enets-master/src/java/org/brownsocks/payments/gateways/enets/pgp/BCPGPProvider.java](https://www.programcreek.com/java-api-examples/?code=neopeak/brownsocks-payments-enets/brownsocks-payments-enets-master/src/java/org/brownsocks/payments/gateways/enets/pgp/BCPGPProvider.java)


