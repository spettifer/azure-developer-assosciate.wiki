[Self-guided course](https://docs.microsoft.com/en-us/learn/modules/protect-apis-on-api-management/)

* APIM is an out-of-the-box or turnkey API gateway solution
    * Others include Nginx, HAProxy
    * Service mesh controllers like Istio (think AKS) or linkerd
    * Azure Application Gateway - provides a managed load balancing service
    * APIM != AAG. AAG would typically sit in front of APIM to provide load management, with APIM managing the actual request management, routing, auth etc
* Removing headers from responses can be an important and powerful part of reducing your attack surface
* An example of why removing headers from an underlying API can be important:
Imagine an API that provides census data. There's a lot of sensitive data in a census so you need to protect it. A standard HTTP response might well contain an `X-Powered-By header` which reveals the underlying tech stack of the API. That provides a clue for a bad actor to start focussing their attention on that stack
* Your underlying API may well expose information about it's own endpoints (which is quite normal in a REST API) or other possible information that might be used for attacks.
* Masking URLs can be achieved with a transformation policy so that your returned data only contains URLs for the APIM instance, not the underlying API and thus conferring the benefits and protections of APIM
* It's considered best practice to secure the back-end API by configuring it to require a client certificate, and then configuring API Management to supply that certificate. In this configuration, no one can call the back-end API directly and circumvent your API Management gateway because they don't have a certificate that's recognized by the back end
    * This doesn't mean you should skip on masking backend URLs that might otherwise be exposed as you would still want to get the benefit of authorisation and rate limiting etc from APIM
* Transformation policies modify the content of an API call and can apply to headers or content
* Types of transformation policy supported by APIM:

| Transform | Description |
| --------- | ----------- |
| Convert JSON to XML | Converts a request or response body from JSON to XML. |
| Convert XML to JSON | Converts a request or response body from XML to JSON. |
| Find and replace string in body | Finds a request or response substring and replaces it with a different substring. |
| Mask URLs in content | Rewrites links in the response body so that they point to the equivalent link through the gateway. |
| Set backend service | Changes the back-end service for an incoming request. |
| Set body | Sets the message body for incoming and outgoing requests. |
| Set HTTP header | Assigns a value to an existing response or request header, or adds a new response or request header. |
| Set query string parameter | Adds, replaces the value of, or deletes a request query string parameter. |
| Rewrite URL | Converts a request URL from its public form to the form expected by the web service. |
| Transform XML using an XSLT | Applies an XSL transformation to the XML in the request or response body. |

* To prevent accidental or malicious excess use of an API, we can apply rate limiting policies to stop users from causing you to incur extra costs or affecting responsiveness for other users, or even taking it down altogether (DoS)
* Rate limited calls return a 429 response
* APIM offers both limit by subscription throttling (for specific API operations) and limit by key (for specific clients)
    * Limit by subscription - assigns a number of calls that can be made over a period of time (for example, 3 calls in a 15s period), but this does allow a single client to use them all up and thus deny any other client in that time period.
        * Can apply to a whole API or just individual operations
        * Important to note that is you set a policy like `<rate-limit calls="3" renewal-period="15" />`, it is the third call that will trigger the 429 response, __*it is not three calls and then the limit kicks in*__
    * Limit by key - allows configuration of different limits by any client request value, such as IP address. Allows a better way to share access between clients.
        * Configured to increment on a specific condition (such as a success response) and count up on a specific key (such as ip address)
        * Three common ways of incrementing the `counter-key` property of the policy:

| Value | Description |
|-------|-------------|
| context.Request.IpAddress | Rates limited by client IP address |
| context.Subscription.Id | Rates limited by subscription ID |
| context.Request.Headers.GetValue("My-Custom-Header-Value") | Rates limited by a specified client request header value |

* A specific example of the last entry in the above table would be rate limiting by originating domain: `context.Request.Headers.GetValue("host")`
* Note that the `<rate-limit-by-key>` policy is not available when your API Management gateway is in the Consumption tier. You can use `<rate-limit>` instead
