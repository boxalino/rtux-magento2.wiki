As base for an organic Magento2 integration, the [API accessor for blocks](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Response/Accessor/Block.php) has been extended to support Magento2 layout XML elements:
* type (the block definition)
* name

In API-terms, a collection/list is returned by the layout block with the accessor **bx-hits**.
Lets consider the bellow **layout block structure**.
[
  {
    "id": 983,
    "uniqueKey": "product_list_sample",
    "parametersJsonScheme": "{\n  \"title\": \"Product List\",\n  \"type\": \"object\",\n  \"properties\": {\n     \"accessor\": {\n      \"type\": \"string\",\n      \"description\": \"hits accessor (typically leave empty)\"\n    },\n \"type\": {\n      \"type\": \"string\",\n      \"description\": \"Recommendation block type (related, upsell, etc)\"\n    }\n  }\n}",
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
        "name": "**model**",
        "values": [
          "Boxalino\\RealTimeUserExperience\\Model\\Response\\Content\\ApiEntityCollection"
        ]
      },
      {
        "name": "name",
        "values": [
          "rtux_api_ids"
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