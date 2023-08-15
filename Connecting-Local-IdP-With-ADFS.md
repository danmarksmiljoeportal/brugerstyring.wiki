This guide describes the process of federating a Local IdP with DMP IdP

# Scope

This guide only applies to federating a Local IdP in a municipality or public sector organization.

This guide does not apply to organizations connecting through Statens IT or NemLog-In.

This guide only covers federation with DMP IdP, and does not cover onboarding your users to DMP Brugerstyring.

This guide assumes, that the organization has users in a local Active Directory and uses Active Directory Federation Services (ADFS3.0 or later) to federate with DMP IdP. This guide does not apply to Azure AD.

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

| Description | Claim Type | AD Property 1) | 
|:----:|-----------|:-----------:|
| Surname (Efternavn) | urn:oid:2.5.4.4 | sn |
| Common Name (Fulde Navn) | urn:oid:2.5.4.3 | displayName |
| User Id (brugerid) | urn:oid:0.9.2342.19200300.100.1.1 | sAMAccountName |
| Unique Account Key | dk:gov:saml:attribute:UniqueAccountKey | 2) |
| Mailadresse | urn:oid:0.9.2342.19200300.100.1.3 | mail | 
| Organisation Id (CVR) | dk:gov:saml:attribute:CvrNumberIdentifier | CVR-nummer |
| UPN | http://www.miljoeportal.dk/userPrincipalName | userPrincipalName | 
| First Name (Fornavn) | http://www.miljoeportal.dk/givenName | givenName |
| Postal Address (Postadresse) | http://www.miljoeportal.dk/postalAddress | streetAddress |
| City (By) | http://www.miljoeportal.dk/l | l |
| Postal Code (Postnummer) | http://www.miljoeportal.dk/postalCode | postalCode |
| Phone Number (Telefonnummer) | http://www.miljoeportal.dk/telephoneNumber | telephoneNumber |
| Mobiltlf | http://www.miljoeportal.dk/mobile | mobile |
| Organization Name (Organisationsnavn) | urn:oid:2.5.4.10 | company |
| objectGUID | http://www.miljoeportal.dk/objectGUID | objectGUID 4) |
| NameID |  | 3) |


**1)** The AD property mapping represents the typical use of Active Directory. It may be different depending on the specific directory.

**2)** The value of Unique account key is created by concatenating cvr, whenCreated, and objectGuid

**3)** The value of NameID is set to the value of unique account key

**4)** The value objectGUID in Active Directory must be Base64 encoded using ADFS built-in claim rule functionality.

## Name Identifier

The Name Identifier in the SAML2.0 token must be set to the value of NameID




