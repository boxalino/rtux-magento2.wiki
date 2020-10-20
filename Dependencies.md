There are different dependencies declared based on the Magento2 setup in place.
Please follow the steps matching your environment details.

### Magento 2.2.11

#### Prerequisites:
1. Update to php 7.2
2. `composer require allure-framework/allure-php-api:1.1.6`
3. `composer require symfony/http-foundation:4.4.2`

#### Setup:
`composer require boxalino/rtux-api-php:2.2.11`

#### Explanation:
updating allure - allows for symfony/http-foundation ^3.0 ^4.0 ^2.0
existing lib versions for symfony/debug and symfony/event-dispatcher does not allow other kernel/http-foundation versions

### Magento 2.3.3-2.3.4
#### Prerequisites:
1. Update to PHP 7.2
2. `composer require symfony/http-foundation:4.4.15` 

#### Setup:
`composer require boxalino/rtux-api-php:2.3.4-p2`

#### Explanation:
* magento/magento2-base 2.3.4-p2 requires symfony/event-dispatcher ~4.1.0|~4.2.0|~4.3.0 
* the required versions of symfony/event-dispatcher are [**compatible**](https://packagist.org/packages/symfony/event-dispatcher#v4.3.11) with **symfony/http-foundation: ^3.4|^4.0**
   * At edit time,  event-foundation _is locked up at_ v5.1.7 (latest version available) ; _a ^4 version is compatible with the rest of composer dependencies._
* rtux-api-php has a dependency on symfony/http-kernel; 
   * http-kernel ^4 require symfony/event-dispatcher ^4.4 - not compatible with the above;
   *  solution: _using a downgraded version for http-kernel_
      * contextual: downgraded http-kernel require to downgrade the symfony/event-dispatcher dependency

_Proposed solution:_ 
1. downgrade symfony/http-foundation in M2.3.4-p2 project
2. require boxalino/rtux-api-php:2.3.4-p2


### Magento 2.3.5
`composer require boxalino/rtux-api-php:2.3.5` (or later)