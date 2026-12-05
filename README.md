# Start Afresh! Delete all non-current version or all tables

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-delete-all-tables.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-delete-all-tables)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-delete-all-tables/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-delete-all-tables/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-delete-all-tables/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-delete-all-tables?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/delete-all-tables/version)](https://packagist.org/packages/sunnysideup/delete-all-tables)
[![License](https://poser.pugx.org/sunnysideup/delete-all-tables/license)](https://packagist.org/packages/sunnysideup/delete-all-tables)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/delete-all-tables/d/monthly)](https://packagist.org/packages/sunnysideup/delete-all-tables)

## TL;DR

There are two tasks here:

- delete all tables (nukes your entire project!)
- delete all older versions (great for a spring-clean)

### Usage

- Run `vendor/bin/sake delete-all-tables` (CLI only) to drop every table.
- Run `vendor/bin/sake delete-all-versioned-data` to remove historic versions only.

Always back up your database before running either task.

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/delete-all-tables
```

### Configuration

In the `_config` folder you will find the `delete-all-tables.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `delete-all-tables.yml.example` files into your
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
