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
This can be redeclared in each block type as the parent block (ex: [ListProduct](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ListProduct.php)) is aware of the type of children it renders (ex: [Item\Block](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Item/Block.php) ). This is achieved by having the child block (product item) implement the [ApiProductBlockAccessorInterface](https://github.com/boxalino/rtux-magento2/blob/master/Api/ApiProductBlockAccessorInterface.php). 

This is a clean strategy that can be replicated for other listing types (ex: blog articles)

