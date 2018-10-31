# Welcome to the active-directory-dotnet-webapi-manual-jwt-validation wiki!

Token validation comprises of two distinct parts.

1. Token Validation
1. Protocol Validation

Token Validation is related to ensuring the token received can be trusted. The checks are similar for most tokens and are usually made up of the following.

1. Signature – Ensures that this token has not been tampered with.
1. Audience – Ensures the recipient is one for whom the token was created for.
1. Issuer – Checks the authority that created the token.
1. Date(s) – Makes sure that the token is not expired, when was it issued.

Protocol Validation is related to ensuring the token arrived according to the protocol specifications. 
For OpenIdConnect, there are some rules that help mitigate different attacks.
The OIDC specification covers these details [OpenID Connect Core 1.0](http://openid.net/specs/openid-connect-core-1_0.html)