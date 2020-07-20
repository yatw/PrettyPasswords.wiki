
# How is data stored?

Data is stored as a file that reside in an Android device's [App-specific files](https://developer.android.com/training/data-storage/app-specific). According to the document, "The system prevents other apps from accessing these locations, and on Android 10 (API level 29) and higher, these locations are encrypted". 

As long as I keep a copy of this file, I can always import the data into other Android devices with the app.


# How is data encrypted?

Data is encrypted using [libsodium-jni](https://github.com/joshjdevl/libsodium-jni), which is a Java binding for the Nacl using the elliptic curve 25519 for authenticate encryption.

There are 2 level of protection, first each tag is encrypted with its own tag password, then all the encrypted version of the tags are encrypted again with the master password. (3 level of protection if you device also has a password =.=)

## How to authentic user

#### When user register
1. User provides a master password, system generates a pair of asymmetric keys, public key (pk) and secret key (sk)
2. SHA-256 hash the master password into a 32-byte array (libsodium symmetric encryption key length is 32 byte)
3. Use the hashed master password as key to symmetricly encrypt the sk into Encrypted Secret Key (esk)
4. The pk, esk is stored visibility in the file

#### When user login
5. When user login with the master password, the password is sha256 hashed into 32 byte array again
6. Use the hashed password to symmetricly decrypt the esk into temporary secret key (tsk)  // temporary because it could be wrong master password
7. Given a valid pair of asymmetric key, you can always generate the pk from sk. So if the master password is correct, the pk generate from tsk will match the original pk stored on file

The password itself is never stored, only the encrypted version of the sk, when we authentic user, only the correct password can decrypt the sk. (**This also mean there is no way to decrypt the data if user forget the password, this is the level of security we are at**)

### How to encrypt and decrypt the whole file
1. When user is created, system also generates symmetric key
2. Take the first half of that symmetric key (first 16 byte) to get half key
3. SHA256 hash the half key to Secret Access Key (sak)
4. **sak is used to symmetricly encrypt and decrypt the whole file**
5. Use the pk and sk to asymmetrically encrypt the half key into XESAK
6. XESAK is stored visibility in the file

#### When user login
7. Use pk and sk to asymmetrically decrypt the XESAK to get half key
8. SHA256 hash half key into SAK
9. Use SAK to symmetricly decrypt the whole file

### How to encrypt and decrypt each tag

##### Encrypt
1. When a new tag is created, user provides a dedicated pretty password for the tag (pp), system also generates a symmetric key (psk)
2. **This psk is used to symmetricly encrypt and decrypt content into eentries**
3. Sha256 hashed the pp into hashedpp
4. Use hashedpp as key to symmetricly encrypt psk into encrypted psk (epsk)
5. epsk is stored visibility in the file (associated with each tag)

##### Decrypt
6. When decrypt tag, user provides pretty password (pp)
7. pp sha256 hashed into hashedpp
8. Use hashedpp to symmetricly decrypt epsk to psk
9. If psk can decrypt the encrypted content back to valid json format string then it is correct password
