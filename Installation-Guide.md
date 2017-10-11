Prepare the environment
=======================

You are free to choose any operating system that runs Docker (>= 1.11) and has
the latest Docker Compose version installed. However this has only been tested on Ubuntu 14 and 16,
so bear that in mind while going through the installation. Some instructions are provided on
the matter in the article [[Setup a base server]].

TellForm will store all of its persistent data in MongoDB (in the mongo container) 
which will be stored in `/mongo/data/`

Pick a version
==============

Mailu is shipped in multiple versions.

- ``stable`` is the default version and features a stable server, it gets bugfixes
  and patches but features are included every month or so after a couple weeks of
  testing. This is the default setting and should match most requirements.

- ``1.0``, ``1.1``, and other version branches feature old versions of TellForm which
  they will not receive any more patches (except for our LTS). As a result we don't recommend and you should
  planning to deploy long term with one of these branches.

- ``latest`` points at the latest build from the master
  development branch. It will most likely contain many more bugs and as a result sholud 
  never be used for a production environment. You are more than welcome to run a serer with ``latest`` to help out with bug reporting and feature testing.

Download the initial configuration files
=====================================

Docker Compose configuration is stored in a file named ``docker-compose.yml``.
Additionally, Mailu relies on an environment file for various settings.
Download the proper template files from the git repository. For `stable`:

```
wget -O docker-compose.yml https://raw.githubusercontent.com/TellForm/TellForm/stable/docker-compose.yml.dist
wget -O .env https://raw.githubusercontent.com/TellForm/TellForm/stable/.env.dist
```

For the latest version (replace with version number otherwise):

```
wget -O docker-compose.yml https://raw.githubusercontent.com/TellForm/TellForm/master/docker-compose.yml.dist
wget -O .env https://raw.githubusercontent.com/TellForm/TellForm/master/.env.dist
```

Then open the ``.env`` file to setup the mail server. Modify the ``ROOT`` setting
to match your setup directory if different from ``/mailu``.

Mdify the ``VERSION`` configuration in the ``.env`` file to reflect the version you picked..

Set the common configuration values
===================================

You *must* modify ``SECRET_KEY`` and set it to a randomly generated 16-bytes (16
characters) value. Be very careful when generating the secret key. You should never
disclose it to anyone either as it would compromise most of your mail server
security.

Modify ``BASE_URL`` to match the domain that you have pointed to your server

Start TellForm
===========

You may now start TellForm. Move the to the TellForm directory and run:

```
docker-compose up -d
```
