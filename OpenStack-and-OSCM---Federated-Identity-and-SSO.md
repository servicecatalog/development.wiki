The following diagram shows possible solution for federated identity and SSO when OSCM is used as IaaS for OpenStack.

![SAML2.0 Service Provider](https://github.com/servicecatalog/development/wiki/images/keystone-sso.png)

OSCM uses WS-Security with SAML token for its SOAP API, and relies on Metro web service stack which is a part of Glassfish. This is why OSCM may need own SAML Token Issuer which is SOAP based, as shown in the diagram above. 
