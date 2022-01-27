[Self-guided course](https://docs.microsoft.com/en-us/learn/modules/improve-api-performance-with-apim-caching-policy/?ns-enrollment-type=LearningPath&ns-enrollment-id=learn.architect-api-integration)

* APIM policies allow API behaviour changes through configuration, e.g. Set limits, convert response formats, enforce security requirements, set up and control a cache
* Polices are executed in order
* Policy documents are XML structures that control API behaviour
* Are executed at four distinct lifecycle stages of a request:
    * Inbound - when request is received
    * Backend - Execute before request is forwarded to managed API
    * Outbound - executed before response is sent
    * On-error - speaks for itself
* Each of the four execution times is represented in XML by its own tag which contains the policy definitions for that stage
* Policies are scoped:
    * Global
    * Product
    * API
    * Operation
* Global:
    * Affects all APIs within the APIM instance
    * In the portal, select the All APIs option in the APIs window and add your policy(ies) to the appropriate stage. This can be done using the GIU or clicking the </> button gives access to the XML structure
* Product:
    * Apply a policy to a product (a collection of one or more imported APIs). Policy at this scope will apply to all APIs in the product
* API:
    * Not surprisingly, this scope affects a single API
* Operation:
    * Applies a policy to a single operation on a single API
    * For example you may want auth on only one endpoint of an API
* You can choose the order in which policies are applied, so for example for a policy with API scope, you can choose to have the higher scoped policies apply before or after by moving the position of the <base /> tag above or below the XML for the API policy. The <base /> tag represents the inherited policies from a higher scope
* Common policies:
    * Restricting access
        * Use Check HTTP Header for a property. If not found, request is dropped
        * Limit Call Rate By Subscription rate limits a subscription
        * Limit Call Rate By Key limits calls by a single access key
        * Restrict Caller's IP does what it says on the tin
    * Authentication
        * Authenticate with Basic enables plain text auth. Should always be protected by HTTPS
        * Authenticate With Client Certificate
    * Cross Domain
        * Allow Cross-Domain Calls permits calls from Flash and Silverlight, if you're still using such garbage
        * CORS allows cross origin resource sharing which is more likely to be useful
        * JSONP allows clients to use padded JSON for secure cross domain calls
    * Transformation 
        * Convert JSON to XML/Convert XML to JSON. Helps make multiple APIs in a product consistent and removes the need to re-engineer APIs purely to offer another response format
        * Transform XML policy allows application of an XSLT template
        * Find and Replace String in Body
        * Mask URLs in Content
        * Set Body can set message text for incoming or outgoing requests
        * Set HTTP Header
        * Set Query String Parameter
        * Rewrite URL (inbound and/or outbound)
* Advanced Policies:
    * Useful for non-standard behaviour
    * Control Flow - applied only when a specific test is passed
    * Forward Request - simply forwards request (although not sure how this is any different to just a request with no policies)
    * Retry - executed until successful or until a count limit is met
    * Send One-Way Request can send a request to a URL without waiting for a response
    * Set Variable allows you to store a value for later use
* Caching
    * Uses outbound policy called cache-store and inbound policy cache-lookup
    * Can store individual values instead of whole responses by using cache-store-value and cache-lookup-value policies. 
    * Values can be removed before expiry by using the cache-remove-policy
    * Could be useful for invariant or rarely changing values that are commonly retrieved
    * Problem:
        * http://<boardgames.domain>/stock/api/product?partnumber=3416&customerid=1128 returns the part number details but the customer id is irrelevant to that data and is used elsewhere. Response is cached
        * Another customer submits http://<boardgames.domain>/stock/api/product?partnumber=3416&customerid=5238 but this will miss the cache since the customer id is different, despite the fact that the return (the part number details) is identical
        * Can use the <vary-by-query-parameter> element within the <cache-lookup> policy
        * Specify <vary-by-query-parameter>partnumber</vary-by-query-parameter> and the return will be cached and only the partnumber is considered when looking for a response, not the customerid
    * Azure will not examine headers to determine cached response suitability. If a header can make a significant difference to a response, the <vary-by-header> element may be used.
    * Within the <cache-lookup> tag there is a vary-by-developer attribute that is defaulted to false. When set to true, APIM will examine the subscription key that the request came from and will only serve a cached response from the same subscription key. Useful if each user should see a different response for the same URL. Same applies with the vary-by-developer-group attribute for user groups
* Using an external cache
    * It is possible to use an external cache such as Azure Cache for Redis if desired. You may choose to do this if:
        * You want the cache to persist when APIM is updated
        * You want greater control over configuration than APIM provides
        * You want more data than the internal cache allows
    * You will need to use external caching if you choose the APIM consumption pricing tier. This is intended for serverless APIs.
