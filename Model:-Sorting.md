**The models part of the _framework layer_ can be used as they are or as parents for custom elements declared in the integration layer.**


In order for the API request to happen, the [ApiSortingModelInterface](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Content/Listing/ApiSortingModelInterface.php) dependency that **has to be declared in the integration layer**.

## About 

In a default Magento2 environment, the sort is described by 2 parameters: field (ex:price) and direction (ex:desc).
As a recommended integration, we suggest to use a combined key field-direction for the sort field (ex: price-desc).
The 2nd option will allow to have extended labels (ex: "Highest price first") as opposed to the generic "Price".

The _ApiSortingModelInterface_ dependency is added with the integration repository.
The [_ApiSorting_](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiSorting.php) is used as "model" for the Layout Block and the [_Sorting_](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Sorting.php) as a block type, as seen bellow:

> [
  {
    "id": 978,
    "uniqueKey": "sorting",
    "parametersJsonScheme": "{\n  \"title\": \"Sorting\",\n  \"type\": \"object\",\n  \"properties\": {\n    \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": **"bx-sort"**,
        "values": [
          "accessor"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_sorting"
        ]
      },
      {
        "name": "**type**",
        "values": [
          "**Boxalino\\RealTimeUserExperience\\Block\\Catalog\\Product\\ProductList\\Sorting**"
        ]
      },
      {
        "name": "template",
        "values": [
          "BoxalinoClientProject_BoxalinoIntegration::api/catalog/product/list/toolbar/sorter.phtml"
        ]
      },
      {
        "name": "**model**",
        "values": [
          "**Boxalino\\RealTimeUserExperience\\Model\\Response\\Content\\ApiSorting**"
        ]
      }
    ],
    "subRenderings": [],
    "route": "visual-elements",
    "reqParams": null,
    "$fromServer": true,
    "parentResource": null,
    "restangularCollection": false,
    "isSelected": true
  }
]


By declaring the **model**, it will be accessed in a [Sorting block](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Sorting.phpp) via [` $this->getBlock()->getModel();`](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ProductList/Sorting.php#L39)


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