[Self-guided course](Protect your APIs on Azure API Management)

* APIM is an out-of-the-box or turnkey API gateway solution
    * Others include nginx, HAProxy
    * Service mesh controllers like Istio (think AKS) or linkerd
    * Azure Application Gateway - provides a managed load balancing service
    * APIM != AAG. AAG would typically sit in front of APIM to provide load management, with APIM managing the actual request management, routing, auth etc
* An example of why removing headers from an underlying API can be important:
Imagine an API that provides census data. There's a lot of sensitive data in a census so you need to protect it. A standard HTTP response might well contain an `X-Powered-By header` which reveals the underlying tech stacxk of the API. That provides a clue for a bad actor to start focussing their attention on that stack