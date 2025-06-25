# 5.0.0
## Tracking
This major contains adjustments for the tracking script flow, for the scenario when the Cookie Restriction Mode is enabled.

Review your Boxalino tracking integration to be in accordance with the changes in:
1. The generic [tracking configuration in js.phtml](https://github.com/boxalino/rtux-magento2/blob/master/view/frontend/templates/js.phtml). This template is only used when [integrated in default.xml in the integration layer](https://github.com/boxalino/rtux-integration-magento2/blob/master/view/frontend/layout/default.xml#L11)
2. The tracking component in your own integration layer - [rtuxApiTracker.js](https://github.com/boxalino/rtux-integration-magento2/blob/master/view/frontend/web/js/rtuxApiTracker.js)

Full change commit for this update [is available here](https://github.com/boxalino/rtux-magento2/commit/37624d6fe33255162de71a8d308e5742fab218e7)

# 4.1.5
## API Request (Facets)
The configured product attribute position is added to the API request. This facilitates providing same order details for the facets as configured in your Magento2 project.

Review the integration laywer for any rewrites of the [`public function getFacetRequestProperties(string $propertyName) : array`](https://github.com/boxalino/rtux-magento2/blob/4.1.5/Model/Api/Context/ListingContextFilterablePropertiesTrait.php#L76)

# 4.1
## Tracking
The tracking script bav2.min.js is included in the html of the page
https://github.com/boxalino/rtux-magento2/blob/4.1.0/view/frontend/templates/js.phtml

For this purpose, update the integration layer JS by removing `$.boxalino.rtuxApiHelper.addTracker();` 
https://github.com/boxalino/rtux-integration-magento2/blob/master/view/frontend/web/js/rtuxApiTracker.js

### Tracking resources
The endpoints for tracking&RTI on **production** have been updated. 
* `//track.bx-cloud.com/static/bav2.min.js` to `//bx-cdn.com/static/bav2.min.js`
* `//track.bx-cloud.com/static/rti.min.js` to `//bx-cdn.com/static/rti.min.js`
The [domains are updated organically in the plugin templates.](https://github.com/boxalino/rtux-magento2/blob/4.1.0/view/frontend/templates/js.phtml)

## API Request endpoint
The API request endpoint is updated from `main.<platform>.com` to `main-gw1.wi-platform-cloud.com`.

# 4.0.1
## RTI
The RTI integration can be activated by updating the admin configurations.
https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/926023683/RTI+Real-Time+Injections

#  3.0.0
### Configuration
The configuration path have been [updated from camelCase to snake_case](https://github.com/boxalino/rtux-magento2/commit/f1b6716a677b2f392e635aacc8822f3c16130c8a). The new keys are: `apiKey` -> `api_key`, `apiSecret` -> `api_secret`, `apiServerKey` -> `api_server_key`. This change will allow to convert configuration paths to environment variable names.
