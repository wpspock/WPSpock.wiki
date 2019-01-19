WP Spock has a few system requirements. However, if you are a newbie in [Composer](https://getcomposer.org/), [npm](https://nodejs.org/en/), please, visit the related website before continuing.

- PHP >= 7+
- git
- composer
- npm
- yarn (suggested)

### Composer

```shell
$ curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```

### Yarn

```shell
$ brew install yarn
```

## Installation

Download the boilerplate in your theme folder

```shell
$ cd wp-content/themes
$ git clone -b master https://github.com/WPSpock/WPScotty.git <your theme folder>
```

Now run composer

```shell
$ composer install
```

and finally run

```shell
$ php spock
```

and you should see

```shell
 __    __  ___   __                  _
/ / /\ \ \/ _ \ / _\_ __   ___   ___| | __
\ \/  \/ / /_)/ \ \| '_ \ / _ \ / __| |/ /
 \  /\  / ___/  _\ \ |_) | (_) | (__|   <
  \/  \/\/      \__/ .__/ \___/ \___|_|\_\
                   |_|


Spock Version 0.1.0

Usage:

 command [options] [arguments]

Available commands:
 deploy                  Create a deploy version
 optimize                Run composer dump-autoload with -o option
```

