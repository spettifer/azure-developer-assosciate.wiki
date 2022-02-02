[Self-guided course](https://docs.microsoft.com/en-us/learn/modules/control-authentication-with-apim/)

* APIM allows you to control who has access to what: You might have an API that offers both free data and proprietary data that should only be accessed by paying customers, for example
* Two methods APIM provides are:
    * Subscriptions
    * Client certificates
* There may also be others, but these seem to be the most common
* Subscriptions are used to segment the access levels of an API
    * Subscription keys for the authorisation to enable access to these sub subscriptions: When a client makes a request a valid subscription key must be included in the HTTP request or it will be rejected
    * Subscription keys are unique, auto-generated keys that can be passed as part of an API call. It is directly related to a subscription, which may be scoped to different areas. This provides granular control over permissions and policies.
    * There are three main scopes:

| Scope	| Details |
|-------|---------|
| All APIs	| Applies to every API accessible from the gateway. |
| Single API	| Applies to a single imported API and all of its endpoints. |
| Product	| [A product is a collection of one or more APIs that you configure in APIM](https://github.com/spettifer/azure-developer-assosciate/wiki/Publish-and-manage-your-APIs-with-Azure-API-Management#productDefn). |

* Subscriptions can be created in the Azure portal, and as usual in Azure there is a primary and secondary key to facilitate easier key cycling
* For products in which subscriptions are enabled, clients must supply a valid key when making calls to the APIs in that product
* Developers ca n obtain a key by submitting a subscription request - but it's not clear how this is done. Presumably if not using the consumption plan, then they may use the developer portal. If they are using the consumption plan, then presumably you would need to manage this part of the workflow externally.
* Subscription keys must be supplied in a header named `Ocp-Apim-Subscription-Key`, or they may be supplied in the URL using the `subscription-key` parameter
