//BEFORE UPGRADE 

//- if setting up on dev

\cp -fr ../../modx-2.6.5-pl/* ./

\cp -fr ../modx-2.6.5-pl/* ./

\cp -fr ../modx-2.6.5-pl/* ./
\cp -fr ../modx-2.6.5-pl/* ./
\cp -fr ../modx-2.6.5-pl/* ./
\cp -fr ../modx-2.2.0-pl/* ./
\cp -fr ../modx-2.3.0-pl/* ./
\cp -fr ../modx-2.4.0-pl/* ./
\cp -fr ../modx-2.5.0-pl/* ./
\cp -fr ../modx-2.6.0-pl/* ./

\cp -fr ../modx-2.2.1-pl/* ./


sudo chmod -R 0777 .

rm -rf core/cache/*



//- if deploying via git

mv .setup setup
mv setup/.htaccess setup/ht.access

======================================================

//to run the setup on the box:::

//AS ROOT:

#setup correct permissions for setup
chgrp -R www-data .
chmod -R 0775 .
rm -rf core/cache/*

//run setup in browser

//AFTER UPGRADE

sudo chmod -R 0755 .

sudo chmod -R 0775 ./assets

sudo chmod -R 0775 ./core/cache


chown -R <<<siteusername>>> *  (if you ran the copy as root)

mv setup .setup
cp core/ht.access .setup/.htaccess
cp config.core.php.bak config.core.php
cp manager/config.core.php.bak manager/config.core.php
cp core/config/config.inc.php.bak core/config/config.inc.php
cp connectors/config.core.php.bak connectors/config.core.php




///////////////////////////

//Config setup in GIT (use if we're deploying to multiple sites):


//if there is no config.core.php.bak do the following before setup is run:

cp config.core.php config.core.php.bak
cp manager/config.core.php manager/config.core.php.bak
cp core/config/config.inc.php core/config/config.inc.php.bak
cp connectors/config.core.php connectors/config.core.php.bak

git rm config.core.php
git rm manager/config.core.php
git rm core/config/config.inc.php
git rm connectors/config.core.php

//add the following to .gitignore:
config.core.php
manager/config.core.php
core/config/config.inc.php
connectors/config.core.php




