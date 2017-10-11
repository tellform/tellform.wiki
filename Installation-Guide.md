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

Set ``POSTMASTER`` to the localpart of the admin address that you plan on creating
on the main domain. For instance, if you main domain is ``domain.tld`` and your
admin localpart is ``admin``, then administrative emails will be sent to
``admin@domain.tld``. This address might also be exposed on some services
(mailer daemon notifications, error pages, etc.) You can later create a mailbox
or an alias for that address.

Set ``HOSTNAME`` to match the public hostname of your mail server. This must
be a fully qualified domain name. All your services (IMAP, SMTP, Web interface,
etc.) will be available using that hostname. If you request a TLS certificate,
it must match the hostname.

Set the `TLS_FLAVOR` (starting with version 1.5) in `.env` to one of the following
values:
- `cert` is the default and requires certificates to be setup manually;
- `letsencrypt` will use the Letsencrypt! CA to generate automatic ceriticates;
- `notls` will disable TLS, this is not recommended except for testing.

Enable optional features
========================

Some of Mailu features are not used by every user and are thus not enabled in a
default configuration.

A Webmail is a Web interface exposing an email client. Mailu webmails are
bound to the internal IMAP and SMTP server for users to access their mailbox through
the Web. By exposing a complex application such as a Webmail, you should be aware of
the security implications such an increase of attack surface. The ``WEBMAIL``
configuration option must be one of the following:

- ``none`` is the default value, no Webmail service will be exposed;
- ``roundcube`` will run the popular Roundcube Webmail ;
- ``rainloop`` will run the popular Rainloop Webmail.

If you plan on exposing a Webmail or if you would like to expose the administration
interface on the public server address, you should set the ``FRONTEND`` configuration
variable properly:

- ``none`` is the default value, no Web interface will be exposed;
- ``traefik`` (new in 1.5) will expose Traefik as a reverse proxy;
- ``nginx`` (deprecated in 1.5) will expose a nginx-based reverse proxy.

Starting with version ``1.3``, the administration interface is not exposed on the
public address by default, even
with a frontend configured, you still need to set the ``EXPOSE_ADMIN`` variable:

- ``yes`` will expose the admin interface in ``/admin``;
- ``no`` (or any other value) will disable this behaviour.

Finish setting up TLS
=====================

Mailu relies heavily on TLS and must have a key pair and a certificate
available, at least for the hostname configured in the ``.env`` file.

If you set `TLS_FLAVOR` to `cert` (starting with version 1.5) or if
you did not enable *certbot*, then you must create a `certs` directory
in your root path and setup a key-certificate pair there:
 - ``cert.pem`` contains the certificate,
 - ``key.pem`` contains the key pair.

Start Mailu
===========

You may now start Mailu. Move the to the Mailu directory and run:

```
docker-compose up -d
```

Finally, you must create the initial admin user account:

```
docker-compose run --rm admin python manage.py admin root example.net password
```

This will create a user named ``root@example.net`` with password ``password`` and administration privileges. Connect to the Web admin interface and change the password to a strong one.

Test before going live
======================

You should test all the critical features before using the mail server for
actual messages:

- Try to send an email to an external service
- On the external service, verify that DKIM and SPF are listed as passing
- Try to receive an email from an external service
- Check the logs (`docker-compose logs -f servicenamehere`) to look for warnings or errors
- Use an open relay checker like [MailRadar](http://www.mailradar.com/openrelay/) to ensure you're not contributing to the spam problem on the internet. All tests there should result in "Relay denied"
- If using DMARC, be sure to check the reports you get to verify that legitimate email is getting through and forgeries are being properly blocked

Your server should now be running!