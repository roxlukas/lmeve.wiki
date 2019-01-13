<h1>Setup instructions</h1>

There is no installer currently, so there is some setup work to get LMeve to run

MyEVEcorner wrote an excellent setup guide here: http://myevecorner.blogspot.com/2015/10/comprehensive-lmeve-install.html

<h3>1. Initial setup</h3>

For Debian/Ubuntu:

**WARNING:** MySQL 5.7 or later has different GROUP BY behaviour - LMeve requires a workaround to work properly until SQL queries are refactored - more details about the workaround are here:

  https://www.sitepoint.com/quick-tip-how-to-permanently-change-sql-mode-in-mysql/

Please make sure to apply the workaround above BEFORE installing LMeve.

  `sudo apt-get install php5 mysql-server php5-mysql php-pear apache2 libapache2-mod-php5 php5-cli libyaml-dev`

Install YAML PECL library for PHP

  `pecl install yaml`

or for PHP version lower than 7.0.0:

  `pecl install yaml-1.3.1`

Configure Apache2

`index.php` and the website itself is in `./wwwroot/` directory. If you can set up your webserver root to this directory, please do so.

*Example:*

```
Alias /lmeve /opt/lmeve/wwwroot
<Directory /opt/lmeve/wwwroot>
    Order allow,deny
    Allow from all
    #uncomment the line below in Apache 2.4; for Apache 2.2 leave it as it is
    #Require all granted 
    Options FollowSymLinks
</Directory>
```

* Go to `./config/ directory`, copy `config-dist.php` to `config.php`
* Set up database credentials and db schemas
```
//database settings
$LM_dbhost='localhost';
$LM_dbname='lmeve';
$LM_dbuser='lmeve';
$LM_dbpass='password';
//LMeve will use static data from this database schema. Can be the same as LMeve $LM_dbname,
//but for the sake of easy SDE updates a different db schema is recommended
$LM_EVEDB='lmeve_sde';
```
* Set up a random new `$LM_SALT` value, save config.php
* For multi-site deployment, make sure correct cookie path is set in $LM_COOKIEPATH, for single LMeve deployment you can leave the default
* Download current `Types` and `Icons` from EVE Online Toolkit page: http://community.eveonline.com/community/fansites/toolkit/
  _**Note:** you can now skip downloading types.zip. If you do, LMeve will use icons from CCP CDN Image Server_
* unpack all PNG files from `Types` to `./wwwroot/ccp_img/` (OPTIONAL)
  * symlinks should work, too: `ln -s /opt/Types/ ccp_img` (OPTIONAL) 
* unpack all PNG files from `Icons/items` to `./wwwroot/ccp_icons/`
  * symlinks should work, too: `ln -s /opt/Icons/items/ ccp_icons`

<h3>2. Database setup</h3>

* Import `./data/schema.sql` file to MySQL database before using LMeve. Remember to set the db config options first in `./config/config.php`
* Import latest static data dump (can be put in different db schema for clarity, for example you can import lmeve db to `lmeve` schema and static data in `sde_crius`. LMeve will always use SDE schema set in `$LM_EVEDB` variable in `config.php` file)
You can download latest static data from Steve Ronuken's website: https://www.fuzzwork.co.uk/dump/
  - unpack downloaded `tar.bz2` file: `tar -xjf mysql-latest.tar.bz2`
  - import the `.sql` file to your SDE schema (for example `sde_crius`):

```
mysql -u username -p
CREATE DATABASE sde_crius;
USE sde_crius;
\. mysql-crius.sql
```

* ~~You need to supplement the SDE with data conatined in YAML files.~~
* ~~YAML loading method 1~~
   * ~~Copy all YAML files (they are included in Steve Ronuken's mysql package, or from official Static Data Export) to `./data/<static_data_schema_name>/`~~
   * ~~Run~~
```
cd bin
php update_yaml.php --all
```
* ~~YAML loading method 2~~
   * ~~Alternatively you can download a pre-built SQL file with YAML data from https://pozniak.pl/lmevedbdump/ It must match the version of SDE you have imported. Import it into the static data database (the same where fuzzworks SQL file went into).~~
* Afterwards you will be able to login using username **admin** and password **admin**
* Remember to change admin password in `Settings` as soon as possible.
* Once you were able to log in to LMeve, please delete the 'INSTALL' file in LMeve root directory
* Add corp API key in `Settings` -> `EVE API Keys`
* Full corp API key works best, but the app will adjust the amount of visible information according to the rights it has been given.

<h3>3. API Poller setup</h3>

* Set up API poller in cron to run every 15 minutes

  `*/15 * * * * 	[path-to-php]/php [path-to-lmeve]/bin/poller.php`
  
