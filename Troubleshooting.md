I'll record solutions to common issues people run into here. For additional problems, please post to our [support forum](http://www.elefantcms.com/forum/) or ask on our [support chat group](https://convore.com/elefantcms/).

## All pages but `/` come up 404

Make sure you've copied the `.htaccess` file to the server. It's often hidden in file browsers since its name starts with a `.` (called dot-files), but FTP programs usually make them visible or have a setting to do so. A trick to make sure you upload all the files is to upload the folder itself then copy the files into your site root.

If that doesn't fix it, and you're using the Apache web server, check that Apache's mod_rewrite module is enabled. This module is used to properly route requests into Elefant.