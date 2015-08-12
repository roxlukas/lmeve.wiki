# Frequently Asked Questions

## How to reset admin password?

1. create empty INSTALL file in main lmeve idrectory (i.e. in the same directory where subdirectories like include, wwwroot etc. exist)
1. using phpmyadmin delete all accounts in 'lmusers' table:
  `DELETE FROM lmusers;`
1. Open web browser, try to login to LMeve as admin/admin
1. remove INSTALL file from lmeve main directory

## How to remove Aideron Technologies logo?

LMeve is skinnable using custom CSS files.

Two files are normally used:
  * **default skin** (shows on the login screen,)
  * **user skin** (the one selected by the user under **Settings** -> **Preferences**

The **Aideron Technologies** logo is part of the default skin - hence it shows on the login screen. to remove it - simply change the default skin in `/config/config.php`

Skin files are in `/wwwroot/css` directory

**Please feel free to create custom skins for your corporation (use any of the existing ones as reference).**

## Where are error logs?

Errors will be in one of the log files under `lmeve/var` directory:

error.txt - database errors (SQL errors)
poller.txt - poller errors, etc.
access.txt - bad logons