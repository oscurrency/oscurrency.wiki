The following has been tested on Ubuntu 11.10:

 sudo apt-get install curl

 sudo apt-get install git-core

 curl -L https://get.rvm.io | bash -s stable

 source ~/.rvm/scripts/rvm

 rvm requirements

 sudo apt-get install build-essential openssl libreadline6 libreadline6-dev curl git-core zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison subversion pkg-config

 rvm install 1.9.3

 git clone git://github.com/oscurrency/oscurrency.git (this is read-only. fork for read/write)

 cd oscurrency/

 rvm gemset create oscurrency

 rvm gemset use oscurrency

 sudo apt-get install postgresql libpq-dev 

 sudo apt-get install imagemagick libmagickcore-dev libmagickwand-dev

 bundle install

 sudo su postgres

 createuser (your username)

 exit

 export PG_USER=(your username)

 export PG_PWD=(your password)

 rake db:create

 rake install

 rake db:seed

 export AMAZON_ACCESS_KEY_ID=(your id for amazon s3)

 export AMAZON_SECRET_ACCESS_KEY=(your secret for amazon s3)

 export S3_BUCKET_NAME=(amazon s3 bucket to store image uploads)

 rails s
