**The models part of the _framework layer_ can be used as they are or as parents for custom elements declared in the integration layer.**


As base for an organic Magento2 integration, the [API accessor for blocks](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Response/Accessor/Block.php) has been extended to support Magento2 layout XML elements:
* type (the block definition)
* name

In API-terms, a collection/list is returned by the layout block with the accessor **bx-hits**.
Lets consider the bellow **layout block structure**:
> [
  {
    "id": 972,
    "uniqueKey": "product_list_api",
    "parametersJsonScheme": "{\n  \"title\": \"Product List\",\n  \"type\": \"object\",\n  \"properties\": {\n     \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    }\n  }\n}",
    "format": null,
    "widgets": [],
    "parameters": [
      {
        "name": "**bx-hits**",
        "values": [
          "accessor"
        ]
      },
      {
        "name": "**template**",
        "values": [
          "BoxalinoClientProject_BoxalinoIntegration::api/catalog/product/listing.phtml"
        ]
      },
      {
        "name": "**type**",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Block\\Catalog\\Product\\ListProduct"
        ]
      },
      {
        "name": "**model**",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Model\\Response\\Content\\ApiEntityCollection"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_product_list"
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

By declaring the **model**, it will be accessed in a [ProductList block](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ListProduct.php) via [` $apiCollectionModel = $this->getBlock()->getModel();`](https://github.com/boxalino/rtux-magento2/blob/master/Block/Catalog/Product/ListProduct.php#L48)

This will mock a Magento2 collection load with [the IDs](https://github.com/boxalino/rtux-magento2/blob/master/Model/Response/Content/ApiEntityCollection.php#L104) returned by the API.

## Requirements
In order to create model classes, they should implement the [AccessorModelInterface](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Response/Accessor/AccessorModelInterface.php).

## Accessor
The model is being accessed with the help of the [AccessorHandler](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Util/AccessorHandler.php#L60).
The AccessorHandler is a construct used by the [Response structure](https://github.com/boxalino/rtux-api-php/wiki/Response) of the PHP API in order to define and structure the API accessors and the models.