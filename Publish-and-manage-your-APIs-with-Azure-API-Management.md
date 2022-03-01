[Self-guided course](https://docs.microsoft.com/en-us/learn/modules/publish-manage-apis-with-azure-api-management/?ns-enrollment-type=LearningPath&ns-enrollment-id=learn.architect-api-integration)

* Purpose of Azure API  Management is to essentially outsource time-consuming boilerplate such as authorisation, rate limiting, caching, etc. Allows you to focus on business logic, not re-inventing the wheel
* OpenAPI Swagger docs are likely to be a good idea (although not strictly a necessity for API Management) - Swashbuckle or similar to generate
* Pricing wise, consumption may well be the way to go - basic tier is ~£100/month, developer £35. Consumption includes 1 million calls/month, but has limitations like no built in caching so you need to provide something (like Azure Redis so that incurs extra cost. Basic tier caching isn't amazing at 50MB per scale out unit, but then it depends what you need to cache.
    * Other than above limits and lack of 'developer portal', consumption is much like basic and standard in terms of feature sets - although standard does feature AAD integration in dev portal, but that may or may not be important
        * Developer portal is the feature which allows external users to test and explore APIs exposed by AAPIM when creating their integrations
    * Multi region deployment only supported in premium and isolated tiers which are mega spendy, so we'd simply need to have a second instance for AP, if we ever wanted that
* First thing - import an API to APIM
* APIM supports:
    * Blank API (i.e. No definition, manually spec all parms)
    * Open API (formerly known as Swagger)
    * WADL
    * WSDL
    * Logic App (Expose logic apps as API endpoints)
    * API App (API hosted within API service in Azure)
    * Function API (Expose functions as a unified API)
* Easiest way to import an API is via portal, but for regular deployments, larger work etc will need to use Azure Powershell
    * In portal, select API from left pane, then Add API
    * Provide link to API spec as a URL or file plus a name
    * Visualise, interact with and pass parms through APIs in the portal
* Policies can alter the behaviour of an API for a consumer through configuration.
* Policies are executed sequentially on requests or responses (so order matters)
* Can includes things like:
    * Call rate limiting to restrict inbound calls
    * Setting inbound and outbound headers
* Policies can be applied and viewed in portal in the Design tab (or through Azure Powershell)
* <a name="productDefn"></a>Products: A Product is a collection of APIs
    * APIs can be assigned to more than one product
    * Can be used to assign APIs to de-facto roles (such as Partners and Suppliers for example - they may share one or more APIs but one may have APIs the other does not and vice versa)
    * Polices can be applied to Products so each Product can have it's own access rules, quotas, terms of use etc independent of other products
    * Use portal to associate APIs with a product (and presumably Azure Powershell?)
    * All pricing tiers except consumption have two default products as standard called Starter and Unlimited.
        * Unlimited is for production API management & has no restrictions on number of attached APIs
        * Starter has a limit of five calls/minute and max 100 API calls/week
        * But you can create as many Products as you want
* Subscriptions and Keys
    * Subscription keys are auto-generated strings to be passed in the header of requests
    * Can be scoped to allow granular control of access
    * Scopes:
        * All APIs
        * Single API
        * Product
    * Anything that calls a protected API must include the key in a header or in the URL
    * Keys can be regenerated at any time (for example if one is compromised)
    * As usual in Azure, there is a primary and secondary to make cycling without downtime easier
    * Developers can submit subscription requests in order to obtain a key
        * May want to investigate if this can be disabled as we wouldn't really want external actors to be able to submit requests
    * Header name is Ocp-Apim-Subscription-Key
    * Query string name is subscription-key
    * Examples using curl:
        * curl --header "Ocp-Apim-Subscription-Key: <key string>" https://<apim gateway>.azure-api.net/api/path
        * curl https://<apim gateway>.azure-api.net/api/path?subscription-key=<key string>
        * No key == 401 Unauthorized response