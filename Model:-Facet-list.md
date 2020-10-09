**The models part of the _framework layer_ can be used as they are or as parents for custom elements declared in the integration layer.**

As base for an organic Magento2 integration, the [API accessor for facet](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Response/Accessor/Facet.php) and [facet value](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Response/Accessor/FacetValue.php) has been extended to support other properties (similar to \Magento\Catalog\Model\Layer\Filter\Item):
* clear url
* select url
* remove url

These properties are not part of the API but they are set on the [ApiFacet model](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiFacet.php#L71)

In API-terms, a collection/list of facets is returned by the layout block with the accessor **bx-facets**.
In the facets Layout Block, by declaring the model, it will be accessed in a Navigation block via [`$this->getBlock()->getModel();`](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Navigation.php#L57)

Additionally, the [ApiFacet model](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiFacet.php) has access to:
1. the list of [**filters**](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Navigation.php#L68)
2. the list of [**active/selected filters**](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Navigation.php#L93)
These 2 lists are being used by the Magento2 **renderer** and **state** children layout elements.

**More information on the [Layered Navigation documentation](https://github.com/boxalino/rtux-magento2/wiki/Layered-Navigation)**