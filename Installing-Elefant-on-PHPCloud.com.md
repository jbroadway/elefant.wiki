> Status: Draft

This tutorial will walk you through installing Elefant on Zend's new [PHPCloud.com](http://www.phpcloud.com/) cloud hosting service.

## 1. Sign up

Here are a few prerequisites you'll need before you can start deploying Elefant to PHPCloud.com:

1. [Install Git](http://git-scm.com/)
2. Sign up at [PHPCloud.com](http://www.phpcloud.com/) (currently in invite-only beta, but I got an invite fairly quickly and may have spare invites to give out too if you message me)
3. On PHPCloud.com, import or generate an access key under `My Account > Access Keys`

Now you're ready to get started.

## 2. Create a container

In the PHPCloud.com admin area, click on `My Containers` then `Create Container`. Enter a name and choose a password for your container, then click `Create Container`. The website will then take a few moments to create a new site container for you at the URL `http://mycontainername.my.phpcloud.com/`.

In the container, you'll see a `Default Application` under the list of `Deployed Applications`. It should have a `git access` button that lets you copy a link to your new site's Git repository. You'll need this link in the next step.

## 3. Download and configure Elefant

Download the latest copy of Elefant at http://github.com/jbroadway/elefant/downloads and unzip it to your computer. Now on the command line, enter the following:

```bash
$ cd /path/to/elefant-0.9.14-rc/
$ git init
$ git add .htaccess *
$ git commit -m "Initial import" .
$ git remote add phpcloud https://myelefanttest@myelefanttest.my.phpcloud.com/git/container-root.git
$ git pull phpcloud master
```

The URL of the remote repository is the one from step 2. Now you can deploy your code, with some modifications we'll be making still, with the following command:

```bash
$ git push phpcloud master
```

## 4. Create the database

Under `Management > Database Management`, you'll see a link to `Manage your database using phpMyAdmin`. Click the link to open phpMyAdmin, then select your database from the left column.

...