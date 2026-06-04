The base rtux-magento2 repository will allow the integration layer to [access Boxalino-specific configurations](https://github.com/boxalino/rtux-magento2/blob/master/etc/di.xml#L69) via the required [BoxalinoRealTimeUserExperienceApi ConfigurationInterface](https://github.com/boxalino/rtux-magento2/blob/master/Helper/Api/Configuration.php).

In the Magento2 back-end, the configurations are in the Stores >> Configurations >> **Boxalino API tab** path.

#### General tab
Boxalino Account Name, ApiKey and the ApiSecret are provided by Boxalino on your account kick-off.

#### Tracker tab
Enabling the tracker will have no change in your setup. This is needed if the [Tracker integration](https://github.com/boxalino/rtux-integration-magento2/wiki/Tracker) has been done.

#### RTI tab
Enabling the RTI is recommended when there are RTI integration use-cases. It requires for the tracker to be enabled as well.
* The **RTI locked** configuration lets you disable _reviewing test configurations_ on your environment. Particularly valuable if you want to lock production setup.

#### REST API tab
* The **REST API URL** can be left empty. It will be set to r-st/main depending on the "Use development index" configurations in use.
* When **Test mode** **(test flag)** is enabled, the JSON request will have the parameters `"test":true` set; in this mode - the JSON request is logged and the tracker debug mode is activated.
* The **JS API Key** is provided by Boxalino; this is an API key for the "PUBLIC_NARRATIVE" domain. This is the API key that will allow your setup to make the [Autocomplete JS requests](https://github.com/boxalino/rtux-integration-magento2/wiki/Autocomplete-(JS))
* When **"Use Development Data Index"** **(dev flag)** is enabled, the JSON request will have the parameters `"dev":true`; this will link your API request to the development data index available for your account. 

> Keep in mind: The development data index access uses different ApiKey/ApiSecret/JS API Key credentials. Please use the credentials (dev=true or dev=false) as they have been provided.

> Read more about [**the available Data Indexes**](https://github.com/boxalino/exporter-magento2/wiki/SOLR-data-indexes).

## Prerequisites
Please make sure the required setup [initilization steps](https://github.com/boxalino/rtux-integration-magento2/wiki#before-you-start) have been done.