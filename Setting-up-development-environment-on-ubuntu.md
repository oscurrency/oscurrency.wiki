(1) install curl

sudo apt-get install curl

(2) install git

bash < <( curl http://rvm.beginrescueend.com/install/git )

(3) install rvm

bash < <( curl http://rvm.beginrescueend.com/releases/rvm-install-head )

(4) add this line to the end of ~/.bash_profile

[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm"  # This loads RVM into a shell session.

(5) install ruby 1.8.7 and dependencies

sudo apt-get install build-essential bison openssl libreadline6 libreadline6-dev curl git-core zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-0 libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev

rvm package install openssl

rvm package install readline

rvm install 1.8.7 --with-openssl-dir=$HOME/.rvm/usr --with-readline-dir=$rvm_path/usr


(6) install postgres

sudo apt-get update

sudo apt-get install postgresql


(7) create postgres user

sudo su postgres

createuser [yourusername]


(8) install rails

rvm 1.8.7

gem install rails -v2.3.11


(9) install pg and rmagick gems

sudo apt-get install postgresql-client libpq5 libpq-dev

gem install pg

sudo apt-get install imagemagick graphicsmagick

sudo apt-get install libmagickcore-dev libmagickwand-dev

gem install rmagick

(10) fork project on github and then clone your fork locally

git clone git@github.com:[yourgithubusername]/oscurrency.git


(11) work off of groupy branch

cd oscurrency

git branch groupy origin/groupy

git checkout groupy


(12) edit development database in config/database.yml

username: [yourusername]

password: [yourpassword]


(13) install required gems

gem install bundler

bundle install


(14) create database

rake db:create


(15) populate database schema

rake db:migrate


(16) create first "default" group & admin/group owner

rake install


(17) set amazon s3 environment variables


AMAZON_ACCESS_KEY_ID

AMAZON_SECRET_ACCESS_KEY

S3_BUCKET_NAME


(17) start server

script/server
