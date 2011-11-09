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

## 3. Setting up the repository

Create a folder and initialize a new Git repository in it as follows:

```bash
$ mkdir myelefanttest
$ cd myelefanttest
$ git init
$ git remote add phpcloud https://myelefanttest@myelefanttest.my.phpcloud.com/git/container-root.git
$ git pull phpcloud master
```

> Note that the URL of the remote repository is the one from step 2. Adjust your command as necessary.

It will prompt you to enter your password, then download a `public` folder into your new repository with a single `default-container-index.html` file in it.

Next, download the latest copy of Elefant from http://github.com/jbroadway/elefant/downloads and unzip it to your `myelefanttest` folder. You should now have a `public` and an `elefant-0.9.14-rc` folder inside your repository.

Now on the command line again, enter the following:

```bash
$ cp -R elefant-0.9.14-rc/* public/
$ git rm public/default-container-index.html
$ git add public/*
$ git commit -m "Initial import of Elefant codebase" public
```

Now we are ready to configure our database and site settings so we can deploy our new website.

## 4. Create the database

Under `Management > Database Management`, you'll see a link to `Manage your database using phpMyAdmin`. Click the link to open phpMyAdmin, then select your database from the left column.

...

## 5. Configure the site

...

## 6. Deploy!

Deploying our site is now just a single command from inside our repository:

```bash
$ git push phpcloud master
```

You should now see your site running at http://myelefanttest.my.phpcloud.com/

To make changes to your site such as customizing your layout and CSS, simply commit them using Git then run the above command to deploy them to your live site.