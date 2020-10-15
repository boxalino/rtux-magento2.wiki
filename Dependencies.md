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

### Magento 2.3.3 - 2.3.4
#### Prerequisites:
1. Update to PHP 7.2
2. `composer require symfony/event-dispatcher:4.4.15` (or more recent)

#### Setup:
`composer require boxalino/rtux-api-php:2.3.4`

#### Explanation:
codeception/codeception 2.4.5 requires symfony/event-dispatcher >=2.7 <5.0 
and symfony/http-kernel requires symfony/event-dispatcher ^4

### Magento 2.3.5
Use latest version available
`composer require boxalino/rtux-api-php:2.3.4`