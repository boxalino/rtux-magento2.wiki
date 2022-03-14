# Magento2 API Call

## DI

In order to make the API call with the use of the [rtux-api-php](https://github.com/boxalino/rtux-api-php) repository, the dependencies have been declared in the [di.xml](https://github.com/boxalino/rtux-magento2/blob/master/etc/di.xml)

Custom accessors have been created for the [Block](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Response/Accessor/Block.php), [Facet](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Response/Accessor/Facet.php) and [FacetValue](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Response/Accessor/FacetValue.php) data-sources. This adapts the Boxalino Layout Blocks structure to the properties Magento2 is familiar with.

***

## Request

The request component is documented in the [rtux-api-php](https://github.com/boxalino/rtux-api-php/wiki/Request) wiki.

### Request Transformer

A Magento2 request is of type \Magento\Framework\App\RequestInterface.
The API has a DI for a [RequestInterface](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/Request/RequestInterface.php) which is used by the [RequestTransformer](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Request/RequestTransformer.php) to create the JSON parameters required (as seen [here](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Request/RequestTransformerAbstract.php#L97)).

For the context of the API, the Magento2 request is wrapped in the [Request](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Request/Request.php). 

### Profile & Session

The profile ID and session ID are required properties and are retrieved from the **cemv** and **cems** cookies.

When a visitor has it`s first encounter with the e-shop on a page _without_ a narrative integrated on it, the cookie is created by the Narrative JS tracker; otherwise, the cookies are managed with the use of an [SetApiCookieObserver](https://github.com/boxalino/rtux-magento2/blob/master/Observer/SetApiCookieObserver.php).

### Request Parameters

The Magento2 request parameters used for listing, sorting, view, etc have been collected in the [RequestParametersTrait](https://github.com/boxalino/rtux-magento2/blob/master/Service/Api/Util/RequestParametersTrait.php) which is reused throughout the repository.

### Request Filters

There is a list of generic filters applied for most requests (visibility, category, status, etc) which are located in the [ContextTrait](ContextTrait). The values are defined in the [*request contexts*](https://github.com/boxalino/rtux-api-php/tree/master/src/Framework/Request)


### Request Contexts

The request contexts are used at the level of the M2 Block to identify the structure of the API request. In the integration guidelines, this  is described under the "Implement the Boxalino RTUX API ContextInterface" step, for any feature.
https://github.com/boxalino/rtux-api-php/wiki/Request


***

## API Call

The API call is done by the [ApiCallServiceInterface](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/ApiCallServiceInterface.php) which is a dependency. In the current repository it is used the logic from the rtux-api-php [ApiCallService](https://github.com/boxalino/rtux-api-php/blob/master/src/Service/Api/ApiCallService.php).

The API call returns the ResponseDefinitionInterface object which is further used as is or transformed in the [ApiResponsePageInterface](https://github.com/boxalino/rtux-api-php/blob/master/src/Framework/Content/Page/ApiResponsePageInterface.php) element.

If the request fails - the service has the **fallback** flag set to "true".

***

## Response

The response is processed as described in the [rtux-api-php wiki](https://github.com/boxalino/rtux-api-php/wiki/Response).


### Fallback strategy
As a practice in the [rtux-integration-magento2](https://github.com/boxalino/rtux-integration-magento2), in order to ensure a fallback strategy, the block used to make the API call extends the default Magento2 block.

Please follow the code comments from the integration repository use-cases.
