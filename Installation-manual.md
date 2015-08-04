<h1>Setup instructions</h1>

There is no installer currently, so there is some setup work to get LMeve to run

<h3>1. Initial setup</h3>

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
* Set up a random new `$LM_SALT` value, save config.php
* For multi-site deployment, make sure correct cookie path is set in $LM_COOKIEPATH, for single LMeve deployment you can leave the default
* Download current `Types` and `Icons` from EVE Online Toolkit page: http://community.eveonline.com/community/fansites/toolkit/
  //Note: you can now skip downloading types.zip. If you do, LMeve will use icons from CCP CDN Image Server //
* unpack all PNG files from `Types` to `./wwwroot/ccp_img/` (THIS STEP IS OPTIONAL)
  * symlinks should work, too: `ln -s /opt/Types/ ccp_img` (THIS STEP IS OPTIONAL) 
* unpack all PNG files from `Icons/items` to `./wwwroot/ccp_icons/`
  * symlinks should work, too: `ln -s /opt/Icons/items/ ccp_icons`

<h3>2. Database setup</h3>

* Import `./data/schema.sql` file to MySQL database before using LMeve. Remember to set the db config options first in `./config/config.php`
* Import latest static data dump (can be put in different db schema for clarity, for example you can import lmeve db to `lmeve` schema and static data in `sde_crius`. LMeve will always use SDE schema set in `$LM_EVEDB` variable in `config.php` file)
You can download latest static data from Steve Ronuken's website: https://www.fuzzwork.co.uk/dump/
  - unpack downloaded `tar.bz2` file: `tar -xjf mysql-latest.tar.bz2`
  - import the `.sql` file to your SDE schema (for example `sde_crius`)

* You need to supplement the SDE with data conatined in YAML files.
* YAML loading method 1
   * Copy all YAML files (they are included in Steve Ronuken's mysql package, or from official Static Data Export) to `./data/<static_data_schema_name>/`
   * Run `php ./bin/update_yaml.php --all` **this can take 10-20 minutes due to slowness of the YAML library**
* YAML loading method 2
   * Alternatively you can download a pre-built SQL file with YAML data from https://pozniak.pl/lmevedbdump/ It must match the version of SDE you have imported. Import it into the static data database (the same where fuzzworks SQL file went into).
* Add corp API key (or keys) to `cfgapikeys` table. keyID goes to `keyID`, vCode goes to `vCode`:

  `INSERT INTO cfgapikeys VALUES (1,'<your-API-keyID>','<your-API-verification-code>');`

You can add more keys if needed (just make sure to change the apiKeyID (first number in the query above) - 1 for the first corp, 2 for the second corp and so on.
* Full corp API key works best, but the app will adjust the amount of visible information according to the rights it has been given.
* Afterwards you will be able to login using username **admin** and password **admin**
* Once you were able to log in to LMeve, please delete the 'INSTALL' file in LMeve root directory
* Remember to change password in `Settings` as soon as possible.

<h3>3. API Poller setup</h3>

* Set up API poller in cron to run every 15 minutes

  `*/15 * * * * 	[path-to-php]/php [path-to-lmeve]/bin/poller.php`
  
