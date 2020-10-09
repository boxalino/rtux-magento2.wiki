## Magento2 default
In Magento2, the Magento\Catalog\Block\Product\ProductList\**Toolbar** block is designed to manage:
1. view mode (list, grid)
2. viewed amount
3. pager (page numbers)
4. limiter (number of displayed products)
5. sorter (sorting options -- selected & available)

## API elements
Due to the modular principle of the Narrative API, there have been designed 3 elements:
1. pagination
2. sorter
3. toolbar - the wrapper for the other 2 elements

Respectively, the [pagination](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Pager.php), [sorting](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Sorting.php) and [toolbar](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Toolbar.php) blocks are available to be used for your Layout Block **type** property.

The toolbar itself is used as a wrapper, it can be combined with both children sorting and pagination or just with one of them (depending on what is to be displayed in your layout) (ex: toolbar+sorter on top and toolbar+pagination on bottom)

## Accessor 
As mentioned in the [API technical documentation](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8749643/Narrative+API+-+Technical+Reference), the following accessor properties have to be defined on the Layout Blocks:
1. for sorting: **bx-sort**
2. for pagination: **bx-pagination**
3. for tooblar: **bx-hitCounts** (optional)

(Layout Blocks JSON samples available in the [integration layer documentation](https://github.com/boxalino/rtux-integration-magento2/wiki) for the according features integration)