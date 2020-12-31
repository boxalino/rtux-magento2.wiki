**The models part of the _framework layer_ can be used as they are or as parents for custom elements declared in the integration layer.**

As base for an organic Magento2 integration, the [API accessor for facet](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Response/Accessor/Facet.php) and [facet value](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Response/Accessor/FacetValue.php) has been extended to support other properties (similar to \Magento\Catalog\Model\Layer\Filter\Item):
* clear url
* select url
* remove url

These properties are not part of the API but they are set on the [ApiFacet model](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiFacet.php#L71)

In API-terms, a collection/list of facets is returned by the layout block with the accessor **bx-facets**.
In the facets Layout Block, by declaring the model, it will be accessed in a Navigation block via [`$this->getBlock()->getModel();`](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Navigation.php#L57)

The provided [ApiFacet model](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiFacet.php) has access to:
1. the list of [**filters**](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Navigation.php#L68)
2. the list of [**active/selected filters**](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Navigation.php#L93)
These 2 lists are being used by the Magento2 **renderer** and **state** children layout elements.

## Accessor
The accessor is declared as a dependency. 
It is required by the [rtux-api-php](https://github.com/boxalino/rtux-api-php) library which facilitates the API integration.

The accessor models in the rtux-api-php are the data-contracts for the standard Boxalino API response structures.
Check the full list of properties for the [facet](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/Facet.php) and [facet value](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/FacetValue.php).

**More information on the [Layered Navigation documentation](https://github.com/boxalino/rtux-magento2/wiki/Layered-Navigation)**

## OPTIONS
### 1. Facet options delimiter
The delimeter for multiple selected facet options is configurable in the _integration layer_ as seen here https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di.xml#L52

### 2. Multiselect facets
This allows the user to select multiple facet values from the layered navigation.
Technically, the facet options are divided with the use of the delimiter (#1).
As presented in [the ApiFacet model](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiFacet.php#L189), a property **allowMultiselect** must be defined on the facet.
    * Go to Intelligence Admin >> Merchandising >> Facets
    * Open the facet, go to _Advanced tab_
    * Add a new property : **allowMultiselect** with value **true**
    * From the _Parameters tab_, set a value for **andSelectedValues** : 
         * true : only the products that have all the selected options set will be returned
         * false : the products that have either of the selected facet options will be returned
    * Save facet, Test & Publish (if test=false)

### 3. Range facets
The most generic range facet is the _price facet_ (field: _discountedPrice_)
The following properties must be configured in Intelligence Admin:
    * from the _Parameters tab_:
        * _numerical_ = true
        * _range_ = true
        * _boundsOnly_ = true
    * from the _Advanced tab_:
        * _rangeFromField_ - the facet name as to appear in URL (ex: min-price)
        * _rangeToField_  - the facet name as to appear in URL (ex: max-price)

## Facets in Intelligence Admin
With the move towards the API integration, all desired facets must be declared in [**Intelligence Admin**](https://github.com/boxalino/rtux-integration-magento2/wiki/Boxalino-Intelligence-Admin#facets)

### Documentation
Check the public wiki page on what every configuration option means:
https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8716345/Facets