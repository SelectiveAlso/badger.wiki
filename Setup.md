This explains how to setup a development environment for Badger. If you don't want to contribute, and just want to see the project, visit mbc.arrowmoon.org after release.

# Setup

## Requirements
* MySQL
* [Composer](https://getcomposer.org/)
* php >= 5.6


## Database setup
1. Create a database in MySQL called `mbcdb`
2. Optional but recommended: Create a user with permissions for only that database. You will need to provide Laravel login information for MySQL



## Project Setup
1. Clone the repo
1. Put the database name and credentials in `.env` (If `.env` doesn't exist, duplicate `.env.example` and rename it to `.env`)
2. Make sure that `PRODUCTION=false`. Currently this only affects database seeders. If you run the seeders with `php artisan db:seed` and it doesn't add fake counselors, you need to change the `PRODUCTION` value in `.env`
3. In the mail section, you can supply a mail driver. Set `MAIL_DRIVER=LOG` if you don't have one set up.
2. From within the repo, run `composer update` and `composer install`
3. Run `php artisan key:generate`
4. Run `php artisan migrate`
5. Run `php artisan db:seed`
6. Run `php artisan serve`

Visit localhost:8000

## Afterwords
### Some helpful tips:
* `php artisan migrate:refresh` will drop all the tables and re-migrate them. Can be very helpful if you'd like to change a column in the database
* By default, `php artisan serve` will serve to port `8000`. When serving, you can say `php artisan serve --port=MY_PORT` and specify a different port
