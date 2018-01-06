# AWS
1. Spin up Wordpress EC2 with default settings
1. Log into Wordpress admin site `<public-ip>/admin`
1. Get password from system log on AWS console
1. Update Wordpress to latest version
1. Optional: Delete Other preinstalled plugins
1. SSH into EC2 machine (`login as: bitnami`)
1. `sudo su`
1. `apt-get update && apt-get upgrade -y`
1. `exit #from sudo user shell`
1. Install WP-CLI (Instructions: http://wp-cli.org/)
1. Download versionpress 4.0 beta from https://github.com/versionpress/versionpress/releases
1. Back on admin site, install VersionPress 4.0-beta 

# Test1:
1. Activate VersionPress BEFORE installing git. It won't fully install, but thats what we want for now
1. `apt-get install -y git`
1. `git config --global user.name "<github username>"`
1. `git config --global user.email "<github email>"`
1. `git clone https://github.com/mdev1200/website-changes-test.git` 
1. Merge newly cloned folder with `~/apps/wordpress/htdocs/`
1. `wp vp restore-site --siteurl='http://localhost/mysite' --require=wp-content/plugins/versionpress/src/Cli/vp.php`
## Problems: If  wp or wp vp throws error. Update wp-config.php file. Remove ALL filters and add `if (!empty)` checks for variables. 

# Test2
1. `sudo apt-get install -y git`
1. `git config --global user.name "<github username>"`
1. `git config --global user.email "<github email>"`
1. Activate VersionPress
1. `cd ~/apps/wordpress/htdocs/`
1. `sudo cp -r wp-content/plugins/versionpress ~/apps/wordpress/`
1. `sudo cp wp-config.php ~/apps/wordpress/`
1. `git init`
1. `git remote add origin git@github.com:mdev1200/website-changes-test.git`
1. `git fetch`
1. `git reset --hard origin/master  # will force all files to match remote repo`
1. `git checkout -t origin/master`
1. Skip these 2 if merge just works
   1. `mv ~/apps/wordpress/versionpress/{.,}* wp-content/plugins/versionpress/ `
   1. `mv ~/apps/wordpress/wp-config.php ~/apps/wordpress/htdocs/`
1.  sudo su -s /bin/bash daemon ()
1. `export PATH=/opt/bitnami/varnish/bin:/opt/bitnami/sqlite/bin:/opt/bitnami/php/bin:/opt/bitnami/mysql/bin:/opt/bitnami/apache2/bin:/opt/bitnami/common/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games`


1. `wp vp restore-site --siteurl='http://<siteurl>' --require=wp-content/plugins/versionpress/src/Cli/vp.php`

