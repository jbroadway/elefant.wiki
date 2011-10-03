This tutorial will walk you through installing Elefant on
[DotCloud](http://www.dotcloud.com/)'s cloud hosting platform.

## 1. Sign up

The first step is to register for a free DotCloud account and to
install their [command line interface](http://docs.dotcloud.com/firststeps/install/).

## 2. DotCloud configurations

To deploy to DotCloud, you need to create a file in the root directory of your Elefant
site called `dotcloud.yml` that describes the structure of the site. For this installation,
the `dotcloud.yml` file will look like this:

```yaml
www:
  type: php
db:
  type: mysql
```

Also create a file named `postinstall` with the following contents:

```bash
#!/bin/sh

cd ~/current
chmod -R 777 cache conf css files install layouts
```

Make sure this file is executable by running this command in the root of your
Elefant deployment on your local computer:

```bash
$ chmod +x postinstall
```

## 3. Initialize the database

Before running the Elefant web installer, we'll need to create a MySQL database
for the site. First, push to DotCloud by running this command, also in the root of
your Elefant deployment on your local computer:

```bash
$ dotcloud push myelefanttest
```

When this has run, it should output something like:

```bash
Deployment finished. Your application is available at the following URLs
www: http://myelefanttest-asd8fdsa.dotcloud.com/
```

Then connect to MySQL and create the database:

```bash
$ dotcloud run myelefanttest.db -- mysql
mysql > CREATE DATABASE elefant;
mysql > \q
```

## 4. Get the database credentials and create the database

Use the following command to get the database credentials that you'll need
for the web installer:

```bash
$ dotcloud info myelefanttest.db
```

Use this info to set the database connection settings in `conf/config.php`,
similar to the following:

```
[Database]

driver = mysql
host = "myelefanttest-asd8fdsa.dotcloud.com:12345"
name = elefant
user = root
pass = "asdf1234asdf1234"
```

Now we can create the database tables like this:

```bash
$ ./conf/elefant install
```

This will output your admin username and password, save these for the
last step.

Since we've made some changes to the config files, we need to push our
changes to the server again via:

```bash
dotcloud push myelefanttest
```

Now we can use the generated username and password at the URL of your new
site plus `/admin`, e.g.:

```
http://elefanttest-asd8fdsa.dotcloud.com/admin
```
