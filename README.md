# Silverstripe Module for Cloudflare Simple

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-cloudflare-simple.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-cloudflare-simple)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-cloudflare-simple/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-cloudflare-simple/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-cloudflare-simple/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-cloudflare-simple?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/cloudflare-simple/version)](https://packagist.org/packages/sunnysideup/cloudflare-simple)
[![License](https://poser.pugx.org/sunnysideup/cloudflare-simple/license)](https://packagist.org/packages/sunnysideup/cloudflare-simple)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/cloudflare-simple/d/monthly)](https://packagist.org/packages/sunnysideup/cloudflare-simple)

## TL;DR

### Add to .env file:

```sh
CLOUDFLARE_PURGE_ZONE_ID="your-zone-id"
CLOUDFLARE_PURGE_API_TOKEN="your-api-token"
```

- `your-zone-id` is your zone ID found on the [Account](https://dash.cloudflare.com/?to=/:account/home) home
- `your-api-token` is an [API token](https://dash.cloudflare.com/profile/api-tokens/) with permission to purging cache

### Add to your yml file:

#### To purge specific hosts

```yml
Sunnysideup\CloudflareSimple\CloudflarePurgeCache:
  purge_hosts:
    - 'example.com'
    - 'test.example.com'
```

#### To purge all hosts

```yml
Sunnysideup\CloudflareSimple\CloudflarePurgeCache:
  purge_hosts:
```

or simply remove the yml file.

### Notes

When running dev flush from CLI, you might see it flush cache twice.  
For the free-tier plan, it might hit the API rate limit when dev flush'ing several times a minute.

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/cloudflare-simple
```

### Configuration

In the `_config` folder you will find the `cloudflare-simple.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `cloudflare-simple.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
