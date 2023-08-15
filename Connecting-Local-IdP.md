This guide describes the process of federating a Local IdP with DMP IdP

# Scope

This guide only applies to federating a Local IdP in a municipality or public organization.

This guide does not apply to connecting organizations through Statens IT or NemLog-In.

This guide only covers federation with DMP IdP, and does not cover onboarding your users to DMP Brugerstyring.

# Connection Process

Before the connection process can start, an organization must have signed a user management contract with DMP. The following connection process assumes this has been completed.

The overall connection process for federating a Local IdP with DMP IdP is:

1. Send SAML2.0 metadata (file or URL) to DMP for your Local IdP test environement. DMP will setup a connection for you on DMP IdP.
1. Setup SAML2.0 connection to DMP Brugerstyring (TEST) in your Local IdP test environment. See [DMP IdP Metadata](#dmp-idp-metadata) for links to metadata.
1. Configure your Local IdP to issue claims according to section [Claims Contract](#claims-contract)
1. Use Demo Application (TEST) to verify that all claims are present. See [Demo Application](#demo-application)
1. Send screenshot of claims in Demo Application (TEST) to DMP
1. Repeat steps 1-5 for your Local IdP in production, when DMP has confirmed that all claims are present.

After successfully completing the connection process, DMP can help you onboarding local administrators to DMP Brugerstyring. 

# Environments

## DMP IdP Metadata

| Purpose | Metadata URL |
|:-------:|--------------|
| TEST | https://log-in.test.miljoeportal.dk/runtime/saml2auth/metadata.idp |
| PROD | https://log-in.miljoeportal.dk/runtime/saml2auth/metadata.idp |

## Demo Application

| Purpose | URL |
|:-------:|--------------|
| TEST | https://administration.test.miljoeportal.dk/identifyclaimapp/default.aspx |
| PROD | https://administration.miljoeportal.dk/identifyclaimapp/default.aspx |


# Claims Contract



