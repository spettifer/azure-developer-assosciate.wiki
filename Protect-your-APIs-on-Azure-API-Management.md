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