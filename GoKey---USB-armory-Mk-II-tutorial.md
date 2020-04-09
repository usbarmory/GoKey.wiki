The following instructions summarizes the steps required to use GoKey on a [USB armory Mk II](https://github.com/f-secure-foundry/usbarmory/wiki).

Pre-requisites
==============

USB armory Mk II
-----------------

GoKey is meant to run on a [USB armory Mk II](https://github.com/f-secure-foundry/usbarmory/wiki) device running its [Debian base image](https://github.com/f-secure-foundry/usbarmory-debian-base_image/releases).

While not mandatory, these instructions cover installation of GoKey with Secure Boot enabled to leverage on all its available security features.

To enable Secure Boot follow [these instructions first](https://github.com/f-secure-foundry/usbarmory/wiki/Secure-boot-(Mk-II)).

It is recommended to keep the Debian installation on a microSD card and GoKey on the built-in eMMC, this way you can use the microSD to update/re-install GoKey and remove it to just run GoKey from internal storage ([changing boot mode](https://github.com/f-secure-foundry/usbarmory/wiki/Boot-Modes-(Mk-II))).

OpenPGP keys
------------

An OpenPGP key suited for smartcard use is recommended, though any existing key should work fine. There are several resources on-line on OpenPGP key creation and should all be applicable to GoKey (as long as the smartcard specific `keytocard` command is not used) but rather keys are exported armored and passed via `PGP_SECRET_KEY` at compile time.

Some good references to start:
  * [Subkeys](https://wiki.debian.org/Subkeys)
  * [Creating newer ECC keys for GnuPG](https://www.gniibe.org/memo/software/gpg/keygen-25519.html)

Finally always ensure that existing keys are imported with minimal content, an
example preparation is the following:

```
gpg --armor --export-options export-minimal,export-clean --export-secret-key ID
```

*IMPORTANT*: Please note that only RSA, ECDSA, ECDH keys are supported. Any other key (such as ElGamal, Ed25519) will not work.

OpenSSH keys
------------

To leverage on GoKey SSH management interface a public key is required for authentication (passed via `SSH_PUBLIC_KEY` at compile time.

The interface can authenticate clients, for that a private key must be generated (passed via `SSH_PRIVATE_KEY` at compile time) via `ssh-keygen`.

Compiling and installing GoKey
===============================

All the following instructions are meant to be executed on the same USB armory Mk II unit where GoKey will be operating.

Dependencies and configuration
------------------------------

1. [Download and install the TamaGo compiler](https://github.com/f-secure-foundry/tamago-go/releases/latest)

2. Configure TamaGo environment variable: `export TAMAGO=/usr/local/tamago-go/bin/go`

3. Set boot device to eMMC: `export BOOTDEV=1`

4. If desired, set any of the following optional OpenPGP cardholder information:

```
export URL=<public key URL>
export NAME=<cardholder name>
export LANGUAGE=<cardholder language>
export SEX=<cardholder sex>
```

5. Set your exported armored OpenPGP key path: `export PGP_SECRET_KEY=<secret key path>`

6. Set the path of OpenSSH public key, to enable client authentication: `export SSH_PUBLIC_KEY=<public key path>`

7. Set the path of OpenSSH server key, to enable server authentication: `export SSH_PRIVATE_KEY=<private key path>`

8. Set the [Secure Boot keys](https://github.com/f-secure-foundry/usbarmory/wiki/Secure-boot-(Mk-II)) path: `export KEYS_PATH=<secure boot keys path>`

9. Set Secure Non-Volatile Storage with forced SSH authentication: `export SNVS=ssh`

10. Download and set the [USB armory repository](https://github.com/f-secure-foundry/usbarmory) environment variable for Secure Boot dependencies:

```
git clone https://github.com/f-secure-foundry/usbarmory
export USBARMORY_GIT=`pwd`/usbarmory
```

Compile GoKey firmware
----------------------

```
git clone https://github.com/f-secure-foundry/GoKey
cd GoKey && make raw_signed
```

Installing GoKey firmware
-------------------------

*WARNING*: the following operations will destroy any previous contents on the internal eMMC card.

The eMMC can be flashed as follows:

```
sudo dd if=gokey_imx6_signed.raw of=/dev/mmcblk1 bs=1M conv=fsync
```

You can now shut down your USB armory Mk II.

Starting
========

1. Ensure that the [boot mode selector](https://github.com/f-secure-foundry/usbarmory/wiki/Boot-Modes-(Mk-II)) is set to eMMC.

2. Plug the USB armory Mk II.

3. SSH to 10.0.0.10, you should see this prompt:

```
  exit, quit			# close session
  help				# this help
  init				# initialize card
  rand				# gather 32 bytes from TRNG via crypto/rand
  reboot			# restart
  status			# display card status
  lock   (all|sig|dec)		# key lock
  unlock (all|sig|dec)		# key unlock, prompts decryption passphrase
```

In case of issues establishing a network connection [this page provides some help](https://github.com/f-secure-foundry/usbarmory/wiki/Host-communication).

4. Initialize the card:

```
> init
imx6_dcp: waiting for key derivation
OpenPGP card initialized
Secure storage .........: true
Secret key .............: 00 11 22 33 44 55 66 77 88 99 AA BB CC DD EE FF 00 11 22 33
Signature subkey .......: AA BB CC DD EE FF 00 11 22 33 44 55 66 77 88 99 AA BB CC DD
               encrypted: true
Decryption subkey ......: 99 88 77 66 55 44 33 22 11 00 FF EE DD CC BB AA 99 88 77 66
               encrypted: true
Authentication subkey ..: missing
```

5. You can unlock required keys through normal `gnupg` use, or do it over SSH as follows:

```
> unlock dec
Passphrase: 
VERIFY: 99 88 77 66 55 44 33 22 11 00 FF EE DD CC BB AA 99 88 77 66 unlocked
```

If `gnupg` will later prompt a PIN for a key unlocked through SSH, just pass any 6 characters dummy value (e.g. 111111) as they key is already unlocked. This way plaintext transmission of the passhprase is prevented.

6. Import the associated card public key on your host.

7. Check `gnupg` status:

```
 gpg --card-status
Reader ...........: USB armory Mk II [Smart Card Control] (0.1) 00 00
Application ID ...: D276000124010304F5ECD209331C0000
Application type .: OpenPGP
Version ..........: 3.4
Manufacturer .....: F-Secure
Serial number ....: AABBCCDD
Name of cardholder: [not set]
Language prefs ...: [not set]
Salutation .......: 
URL of public key : [not set]
Login data .......: [not set]
Signature PIN ....: forced
Key attributes ...: rsa2048 rsa2048 rsa4096
Max. PIN lengths .: 254 127 127
PIN retry counter : 3 0 0
Signature counter : 0
Signature key ....: AABB CCDD EEFF 0011 2233  4455 6677 8899 AABB CCDD
      created ....: 2020-03-06 09:46:18
Encryption key....: 9988 7766 5544 3322 1100  FFEE DDCC BBAA 9988 7766
      created ....: 2020-03-06 09:45:53
Authentication key: [none]
General key info..: sub  nistp521/66778899AABBCCDD 2020-03-06 Test NIST P-521
sec#  nistp521/0102030405060708  created: 2020-03-06  expires: never
ssb>  nistp521/DDCCBBAA99887766  created: 2020-03-06  expires: never
                                 card-no: F5EC AABBCCDD
ssb>  nistp521/66778899AABBCCDD  created: 2020-03-06  expires: never
                                 card-no: F5EC AABBCCDD
ssb#  nistp521/0807060504030201  created: 2020-03-06  expires: never
```

The `>` after key type tags indicate that the key is stored on a smartcard, therefore such keys can now be used with `gnupg` through GoKey.

![GoKey demo](https://github.com/f-secure-foundry/GoKey/wiki/media/gokey-usage.gif)