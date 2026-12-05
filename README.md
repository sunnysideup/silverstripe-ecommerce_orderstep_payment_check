# Silverstripe ecommerce orderstep payment check module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-ecommerce_orderstep_payment_check.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-ecommerce_orderstep_payment_check)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-ecommerce_orderstep_payment_check/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-ecommerce_orderstep_payment_check/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-ecommerce_orderstep_payment_check/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-ecommerce_orderstep_payment_check?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/ecommerce_orderstep_payment_check/version)](https://packagist.org/packages/sunnysideup/ecommerce_orderstep_payment_check)
[![License](https://poser.pugx.org/sunnysideup/ecommerce_orderstep_payment_check/license)](https://packagist.org/packages/sunnysideup/ecommerce_orderstep_payment_check)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/ecommerce_orderstep_payment_check/d/monthly)](https://packagist.org/packages/sunnysideup/ecommerce_orderstep_payment_check)


## TL;DR

### silverstripe Send Payment Reminder

Adds an orderstep to e-commerce where non-paid orders are followed up.  In that email, you can ask the customer to

a. cancel the order
b. pay for it

### Installation

Please install in `app/_config/ecommerce.yml` as follows:

```yml

OrderStep:
  order_steps_to_include:
    # more steps here ...
    stepX: OrderStepPaymentCheck
    # more steps here ...

```
X is the step number.

Note that this step replaces the `OrderStep_Paid` in most cases.  After that you will need to run a `dev/build?flush` and delete any Ordersteps that can be deleted (see: `http://app.co.nz/admin/shop/OrderStep`).

After the flush you may also need to manually remove the 'Paid' step from the Order Step Settings.

### email template

In your template `OrderStepPaymentCheck_Email`, you want to add a $Order.RetrieveLink.  

### CMS Settings

You also want to make sure that customer can cancel and can pay if the order has not been paid yet (see: `http://app.co.nz/admin/shop/OrderStep`).


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/ecommerce_orderstep_payment_check
```

### Configuration



In the `_config` folder you will find the `ecommerce_orderstep_payment_check.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `ecommerce_orderstep_payment_check.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
