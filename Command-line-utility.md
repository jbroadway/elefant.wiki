Elefant comes with a command line utility for helping automate certain tasks. This includes:

* Creating scaffolding for new apps
* Building translation indexes for multilingual sites
* The command line installer
* Password helpers

To use it, run the following commands:

```bash
$ cd /path/to/your/site
$ ./conf/elefant
```

This will output the help info with a list of commands and their usage:

```
== Elefant framework command line utility ==

Usage:

  $ cd /path/to/my/site
  $ elefant COMMAND

Commands:

  install                          Run the command line installer
  build-app <appname>              Build the scaffolding for an app
  build-translation <lang>         Build a translation index
  generate-password <length(8)>    Generate a random password
  encrypt-password <password>      Encrypt a password for the db
```

You can also install the app using PEAR like this:

```bash
$ cd /path/to/your/site
$ pear install conf/package.xml
```

Now the `elefant` utility is available in your path and you can use it via:

```bash
$ cd /path/to/your/site
$ elefant build-app myapp
```

