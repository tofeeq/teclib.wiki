# Tecnotch Payment Library

Tecnotch payment library can be used to integrate payment solutions into your website i.e processing payments, saving customer, saving credit card, retrieving customer, retrieving creditcard id, using credit card id to pay.

## How to install
Git clone or download the repo in your project

## How to use 
Require the Tecnotch Bootstrap file in your script and create payment object

```php
require_once 'Tecnotch/bootstrap.php';
use \Tecnotch\Payment\Factory as Factory;
//create standard payment i.e user has to pay on PayPal site
$payment = Factory::simplePayment();
```