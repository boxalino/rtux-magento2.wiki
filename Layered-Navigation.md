# Magento2 Facets

Per Magento2 LayeredNavigation default layout, the facets are located in the "left" position of the view.
For this purpose, the facets Layout Block will have configured the property **"position":"left"** .

In Magento2 the LayeredNavigation depends on the context (category, search).
They are defined as **virtualType** for the Magento\LayeredNavigation\Block\Navigation block.
The Magento\LayeredNavigation\Block\Navigation, within it`s template, is aware of:
- the active/selected facets
- the available filters

In Magento2 the LayeredNavigation is aware of an element "renderer" and "state":
* _renderer_ is responsible for rendering the filter options
* _state_ displays the active filters

Having this in mind, the proposed elements (blocks, models) follow the same strategy as Magento2.
This is desired in order for other Magento2 integrators to feel comfortable operating the API integration and maintaining it in their projects.

# API Facets
The blocks provided under the [LayeredNavigation](https://github.com/boxalino/rtux-magento2/tree/master/Block/LayeredNavigation) namespace have been designed to organically work on a Magento2 e-shop.

1. [Boxalino\RealTimeUserExperience\Block\LayeredNavigation\Navigation](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Navigation.php) extends from the base Magento2 Navigation block for an efficient fallback strategy.
  * it is used as the source for the [virtualType declarations in the integration layer](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/frontend/di.xml); this allows a clean and transparent integration.
  * it uses CurrentApiResponseRegistryInterface and CurrentApiResponseViewRegistryInterface as dependencies in order to access the active request; if there is no active request - a new request is done in the `protected function _prepareLayout()`.
  * it is aware of the context (search, navigation, other page) based on the DI for ContextInterface;
  * more information on the dependencies is available in the [Facets:navigation wiki](https://github.com/boxalino/rtux-integration-magento2/wiki/Facets:-navigation)

2. [Boxalino\RealTimeUserExperience\Block\LayeredNavigation\Layer\Navigation](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Navigation.php) is the base for a Boxalino Layout Block.
  * if present, loads in the layout the [_renderer/ApiFacetListBlockAccessorInterface_](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Navigation.php#L180) and the [_state/ApiSelectedFacetListBlockAccessorInterface_](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Navigation.php#L186) children.
  * creates the filter collection; it [selects the filters](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Navigation.php#L76) that have **"position":"left"** defined
  * sets the active filters for the state child 

3. [Boxalino\RealTimeUserExperience\Block\LayeredNavigation\Layer\State](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/State.php) handles the active/selected filters.

4.  [Boxalino\RealTimeUserExperience\Block\LayeredNavigation\Layer\Filter](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Filter.php) handles individual filter for rendering. 

Thanks to a narrative integration, the facets view can be as diverse as desired.
This can be achieved by extending the Filter block in order to decide what template to be renderered based on different facet properties configured in Boxalino Intelligence Admin.

Check the integration guidelines for some generic samples.


## Accessor

The accessor is declared as a dependency. It is required by the [rtux-api-php](https://github.com/boxalino/rtux-api-php) library which facilitates the API integration.

The accessor models in the rtux-api-php are the data-contracts for the standard Boxalino API response structures.
Check the full list of properties for the [facet](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/Facet.php) and [facet value](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/FacetValue.php).

Due to the complex nature of Magento2 filters (as seen in \Magento\Catalog\Model\Layer\Filter\Item) extra-properties are required:
 - remove url
 - select url
 - clear url

These exist at the level of facet value/filter item and are part of the Magento2 [ApiFacetValue accessor](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Response/Accessor/FacetValue.php). The properties are set with the use of the **model**.


## Model

All Magento2 product attributes are available in the Boxalino data-index. Howether, there are some filter-naming rules:
   * Magento2 attributes use the **products_** suffix attached.
   * Custom attributes (originating in the Data Intelligence or in BigQuery) have a **bx_** or **bq_** suffix.
   * The price is _discountedPrice_, group by is done by _products_group_id_, title is _title_

As a practice, the Boxalino Layout Block must have a model defined.
The model is used in order to structure and present the API response.

When [the facet model is requested](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Navigation.php#L53), it triggers a chain of events:
 1. it loops through the bx-facets content; with the use of the declared "facet" accessor - creates the facets list.
 2. it sets the facets label (for ex: if it is not provided in the facet configuration in Boxalino Intelligence, it is accessed from the [attribute model](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiFacet.php#L87))
 3. it creates the list of _active facets_
 4. it adds the [additional properties](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiFacet.php#L73) for the facet value/filter item accessor 

The provided [ApiFacet Model](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiFacet.php) is only in use if declared in the Layout Block "model" property. 

During the integration, it can be used as a base or entirely customized.