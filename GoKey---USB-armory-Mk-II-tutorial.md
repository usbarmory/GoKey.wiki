The following instructions summarizes the steps required to use GoKey on a [USB armory Mk II](https://github.com/f-secure-foundry/usbarmory/wiki).

Pre-requisites
==============

USB armory Mk II
-----------------

GoKey is meant to run on a [USB armory Mk II](https://github.com/f-secure-foundry/usbarmory/wiki) device running its [Debian base image](https://github.com/f-secure-foundry/usbarmory-debian-base_image/releases).

While not mandatory, these instructions cover installation of GoKey with Secure Boot enabled to leverage on all its available security features.

To enable Secure Boot follow [these instructions first](https://github.com/f-secure-foundry/usbarmory/wiki/Secure-boot-(Mk-II)).

It is recommended to keep the Debian installation on a microSD card and GoKey on the built-in eMMC, this way you can use from the microSD to update/re-install GoKey and remove it to just run GoKey from internal storage ([changing boot mode](https://github.com/f-secure-foundry/usbarmory/wiki/Boot-Modes-(Mk-II))).

OpenPGP keys
------------

An OpenPGP key suited for smartcard use is recommended, though any existing key should work fine. There are several resources on-line on OpenPGP key creation and should all be applicable to GoKey (as long as the smartcard specific `keytocard` command is not used) but rather keys are exported armored and passed via `PGP_SECRET_KEY` at compile time.

Some good references to start:
  * [Subkeys](https://wiki.debian.org/Subkeys)
  * [Creating newer ECC keys for GnuPG](https://www.gniibe.org/memo/software/gpg/keygen-25519.html)

Finally always ensure that existing key are imported with minimal content, an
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

6. Set the path of OpenSSH public key for client authentication: `export SSH_PUBLIC_KEY=<public key path>`

7. Set the path of OpenSSH private key for server authentication: `export SSH_PRIVATE_KEY=<public key path>`

8. Set the [Secure Boot keys](https://github.com/f-secure-foundry/usbarmory/wiki/Secure-boot-(Mk-II)) path: `export SSH_KEYS=<secure boot keys path>`

9. Set Secure Non-Volatile Storage with forced SSH authentication: `export SNVS=ssh`

Compile GoKey firmware
----------------------

```
git clone https://https://github.com/f-secure-foundry/GoKey
cd GoKey && make raw_signed
```

Installing GoKey firmware
-------------------------

*WARNING*: the following operations will destroy any previous contents on the external microSD card.

The microSD card can be flash as follows:

```
sudo dd if=gokey_imx6_signed.raw of=/dev/mmcblk0 bs=1M conv=fsync
```