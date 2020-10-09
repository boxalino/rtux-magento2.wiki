In order for the API request to happen, the [ApiSortingModelInterface](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Content/Listing/ApiSortingModelInterface.php) dependency that has to be declared **in the integration layer**.

## About 

In a default Magento2 environment, the sort is described by 2 parameters: field (ex:price) and direction (ex:desc).

As a recommended integration, we suggest to use a combined key field-direction for the sort field (ex: price-desc).

The 2nd option will allow to have extended labels (ex: "Highest price first") as opposed to the generic "Price".

The _ApiSortingModelInterface_ dependency is added with the integration repository.
The _ApiSorting_ is used as "model" for the Layout Block.

## Elements
The ApiSortingModelInterface is used:

1.  in the [API RequestTransformer](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Request/RequestTransformerAbstract.php#L275) in order to set/validate the sorting rule for the request.
2. for the [Sorting block](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Sorting.php), that manages the sorting options available on the store frontend.

In the framework repository is provided the structure which is used:
1. [ApiSorting model](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiSorting.php)

  * it is used as a **"model"** property on the **sorting** Boxalino Layout Block.
  * it covers the accessor for **bx-sort**, which has access to active sort and the sorting options

2. [ApiSortingOption model](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiSortingOption.php)
  
  * used for [creating sorting options](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiSorting.php#L36) available for the integration

## Integration

As seen in the [integration layer documentation](https://github.com/boxalino/rtux-integration-magento2/wiki/Sorting#integration):

1. Declare the [DI preference](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di.xml#L12) 
2. Identify the desired frontend sorting options (field and label)
3. Identify the Boxalino fields required for as data-source 
4. [Add the sorting options as arguments](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di.xml#L13) to the model.