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
* Certificates provide TLS mutual authentication between the client and the API gateway
    * Can configure APIM to allow only requests with certs containing a specific thumbprint
    * Auth at the gateway level is handled through inbound policies
* APIM can inspect certs in requests and check for properties, for eaxmple:

| Property | Reason |
|----------|--------|
| Certificate Authority (CA) | Only allow certificates signed by a particular CA. |
| Thumbprint | Allow certificates containing a specified thumbprint. |
| Subject | Only allow certificates with a specified subject. |
| Expiration Date | Only allow certificates that have not expired. |

* Props are not mutually exclusive: Can be combined to form policy requirements, e.g. cert has not expired __and__ is signed by specific authority
* Certs are signed to verify they are genuine. Inspect to verify. Two common ways to do this are:
    * Check the issuer. If this is an issuer you trust then use the cert. This can be automated by configuring trusted authorities in the Azure portal
    * If the cert came from a partner, verify that is came from them. If delivered in person then you know it's legit (self signed certificates). __N.B.__ The course does not state at this point how you verify a partner: This may need further research
* Consumption tier will accept client certs, but you must explicitly enable their use. Achieved in the __custom domains__ config pane. Not required in other tiers.
* Example policy that returns 403 if there is no cert or the thumbprint is bent compared to one specific, expected thumbprint:
```xml
<choose>
    <when condition="@(context.Request.Certificate == null || context.Request.Certificate.Thumbprint != "desired-thumbprint")" >
        <return-response>
            <set-status code="403" reason="Invalid client certificate" />
        </return-response>
    </when>
</choose>
```
* Example policy that returns 403 if cert is missing, the certificate cannot be found in the known list or if any thumbprints are bent compared to the known list:
```xml
<choose>
    <when condition="@(context.Request.Certificate == null || !context.Request.Certificate.Verify()  || !context.Deployment.Certificates.Any(c => c.Value.Thumbprint == context.Request.Certificate.Thumbprint))" >
        <return-response>
            <set-status code="403" reason="Invalid client certificate" />
        </return-response>
    </when>
</choose>
```
* Example policy that returns 403 if cert is missing,  the certificate is not from a trusted issuer or the subject is not the expected value:
```xml
<choose>
    <when condition="@(context.Request.Certificate == null || context.Request.Certificate.Issuer != "trusted-issuer" || context.Request.Certificate.SubjectName.Name != "expected-subject-name")" >
        <return-response>
            <set-status code="403" reason="Invalid client certificate" />
        </return-response>
    </when>
</choose>
```
* Note that you can combine certs with subscription keys and indeed should do as sub keys are for authorisation if you use certs for authentication