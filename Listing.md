# Magento2 listing elements

## Elements

Based on the Magento2 layout, the following elements are part of a product listing (on category views/search results/etc):
1. Product List (\Magento\Catalog\Block\Product\ListProduct)
2. Product Item (\Magento\Catalog\Block\Product\ProductList\Item\Block)
3. Toolbar (\Magento\Catalog\Block\Product\ProductList\Toolbar)
4. Pager (\Magento\Theme\Block\Html\Pager)
5. Sorter (via template)

The above elements can be mapped to Boxalino response accessors as well:
1. _bx-hits_ for product collection
2. _bx-hit_ for product item
3. _bx-pagination_ for pagination
4. _bx-sort_ for the sorter

**The blocks & rendering strategy part of the repository is used as guideline. The integrator has the responsibility to decide on how the JSON response is displayed. Make use of the additional code comments in order to make a decision or to get technical insight into the chosen strategy.**

## API Blocks

As presented in the [integration repository](https://github.com/boxalino/rtux-integration-magento2) JSON samples, the recommended structure for a Magento2 Layout Block includes 2 other properties which are used in order to mock a layout block generation:
* **name** - the block name in the layout
* **type** - the block type(class) in the layout
* **template** - the block template (optional)

This matches the [block accessor model](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Response/Accessor/Block.php) declared as a dependency. 

### Block rendering

In order to keep the integration consistent and transparent, the [ApiRendererInterface](https://github.com/boxalino/rtux-magento2/blob/master/Api/ApiRendererInterface.php) is used as a base for the blocks. 

In order to assist the integration, the most common functions can be accessed via the [ApiBlockTrait](https://github.com/boxalino/rtux-magento2/blob/master/Block/ApiBlockTrait.php) which is used across the proposed blocks.

Each API Block has access to create the children blocks (accessed via _ public function getBlocks()_).
Each API Block has access to its` own definition (_public function getBlock()_);
The function that creates the block is the 
`public function getApiBlock(ApiBlockAccessorInterface $block) : ?ApiRendererInterface;`

The ApiBlockTrait has a base generic function declaration but, as a practice, because the blocks provided have dedicated use, the `public function getApiBlock` is then redeclared in some of the blocks.

This is done because the parent block is aware of the type of children it renders (ex: [ListProduct](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ListProduct.php) expects [Item\Block](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Item/Block.php), the [Navigation](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Navigation.php) block expects to render an [facet renderer](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/Filter.php) and a [state child](https://github.com/boxalino/rtux-magento2/blob/master/Block/LayeredNavigation/Layer/State.php)). 

This is achieved by having the child block (product item) implement the [ApiProductBlockAccessorInterface](https://github.com/boxalino/rtux-magento2/blob/master/Api/ApiProductBlockAccessorInterface.php), the state child - [ApiSelectedFacetListBlockAccessorInterface](https://github.com/boxalino/rtux-magento2/blob/master/Api/ApiSelectedFacetListBlockAccessorInterface.php), the facet renderer - [ApiFacetListBlockAccessorInterface](https://github.com/boxalino/rtux-magento2/blob/master/Api/ApiFacetListBlockAccessorInterface.php), etc.

This is a clean strategy that can be replicated for other listing types (ex: blog articles)

## API to Magento2 definitions

Based on the above motivation, the following block types can be re-used within the definition of the Boxalino Layout Blocks which are used on the narrative layout:
1. [API ListProduct](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ListProduct.php), implements ApiListingBlockAccessorInterface; it does not extend the Magento2 ListProduct blocks; the proposed template in the integration repository is very similar to the default Magento2 template.
2. [API Product Item Block](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Item/Block.php), implements ApiProductBlockAccessorInterface and is expected to have access to a product via _getProduct()_; the product is set from the parent block (ex: API ListProduct) which has a loaded collection; to ensure a fallback, it extends the Magento2 Item\Block.
3. [API Toolbar](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Toolbar.php): Due to the _recommended_ atomic design of the narrative layout, the toolbar itself is a wrapper for the pagination/sorter and other elements. 
4. [API Sorter](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Sorting.php) can be used with the default Magento2 template (Magento_Catalog::product/list/toolbar/sorter.phtml). The active sorting options are accessed via the model [ApiSortingModelInterface](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiSorting.php) which accesses the Boxalino bx-sort accessor.
5. [API Pager](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Pager.php) extends the Magento2 theme pager and can be used with the default Magento2 template. Because Toolbar and Pager blocks have been isolated, some functions have been migrated.

## API Accessor Models
1. [API Entity Collection](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiEntityCollection.php) can be declared as a **model** for the bx-hits Layout Block
2. [Sorting](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiSorting.php) has to be declared as a DI as [described in the wiki](https://github.com/boxalino/rtux-integration-magento2/wiki/Sorting)


