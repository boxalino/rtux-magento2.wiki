The following requirements have to be met for a RealTimeUserExperience project:

1. Magento 2.x
   * There are no restrictions towards the Magento 2 version/patch in use, as long as the rest of the composer dependencies are met.
   * The Boxalino codebase does not alter or update any of the Magento2 componenets; Any implementation is handled in the integration layer by the integration team;

2. [PHP 7.2 at least](https://github.com/boxalino/rtux-magento2/blob/master/composer.json#L15)
   * PHP 7.2 will reach [end of life](https://www.php.net/supported-versions.php) at the end of November 2020; for this reasons, please use a PHP version of 7.2 or more.
   * According to [public benchmarks](https://www.phoronix.com/scan.php?page=news_item&px=PHP-7.2-Beta-1), PHP 7.2 runs 13% faster than 7.1 and 20% faster than 7.0 and it’s 250% faster than PHP 5.6
   * For older PHP versions: upgrading to 7.2 ensures the latest security updates are supported continuously by the community.

3. PHP Settings:
   * memory_limit : 2GB - same as the Magento 2 PHP memory_limit requirement;

4. Other [dependencies](https://github.com/boxalino/rtux-magento2/wiki/Dependencies)
   * [rtux-api-php](https://github.com/boxalino/rtux-api-php)
   * the Symfony libraries (for service contracts, dependency injection, etc) as seen on the [RealTimeUserExperienceApi list](https://github.com/boxalino/rtux-api-php/blob/master/composer.json#L23)


## Compatibility
Tag >1.4.0 are compatible with Magento 2.3.x
Tag >2.2.0 are compatible with Magento 2.4.3 and beyond
