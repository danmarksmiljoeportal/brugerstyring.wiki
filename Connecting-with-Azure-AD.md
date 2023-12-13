This guide describes the process of federating Azure AD with DMP IdP.
# Scope

This guide applies to federating Azure AD with a municipality.

It assumes that the organization has already migrated to BS2 and has existing users in BS.

Additionally, it assumes that the organization is already created in BS2 and that all users coming from the Azure AD federation will become new users in BS2.

# Connection Process

Before the connection process can start, an organization must have signed a user management contract with DMP. The following connection process assumes this has been completed.

The overall connection process for federating Azure AD with DMP IdP is:

1. Send SAML2.0 metadata (file or URL) to DMP for Azure AD test environement. DMP will setup a connection on DMP IdP.
1. Setup SAML2.0 connection to DMP Brugerstyring (TEST) in Azure AD test environment. See [DMP IdP Metadata](#dmp-idp-metadata) for links to metadata.
1. Configure Azure AD to issue claims according to section [Claims Contract](#claims-contract)
1. Login to Demo Application (TEST) to verify that all claims are present. See [Demo Application](#demo-application)
1. Send screenshot of claims in Demo Application (TEST) to DMP
1. Repeat steps 1-5 for Azure AD in production, when DMP has confirmed that all claims are present.

After successfully completing the connection process, DMP can help onboarding local administrators to DMP Brugerstyring. 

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

| Description | Claim Type | 
|:----:|-----------|
| First Name (Fornavn) | http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname | 
| Surname (Efternavn) | http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname |
| Common Name (Fulde Navn) | http://schemas.microsoft.com/identity/claims/displayname |
| E-mail | http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress |
| User Id (brugerid) | http://schemas.microsoft.com/identity/claims/objectidentifier |
| Organisation Id (CVR) | dk:gov:saml:attribute:CvrNumberIdentifier |

# Azure AD Configuration

Open Azure AD > **Enterprise applications**:

![azure_ad_enterprise_application](./Images/AzureAD/azure_ad_enterprise_application.png)

Select **New application** > **Create your own application**:

![azure_ad_create_application](./Images/AzureAD/azure_ad_create_application.png)

Open the newly created application > **Set up single sign on**

![azure_ad_setup_sso](./Images/AzureAD/azure_ad_setup_sso.png)

Select the SAML option. On the SAML configuration page, select the **Upload metadata file** option. Download the metadata file at [DMP IdP Metadata](#dmp-idp-metadata) (Opens in new window or tab) and upload it. Click to save on the next screen. The result will look like this:

![azure_ad_sso_setup_metadata](./Images/AzureAD/azure_ad_sso_setup_metadata.png)

Select **Edit** in the **Attributes & Claims section**. On the
**Attributes & Claims** blade, select the required claim that you want to modify. 

Enter the constant value in the **Source attribute** as per your organization and select **Save**.

![azure_ad_constant_value](./Images/AzureAD/azure_ad_constant_value.png)

When setting up an upstream Identity Provider for Azure AD in Identify, you'll require the metadata link shown in the screenshot below: 

![azure_ad_sso_metadata_link_import](./Images/AzureAD/azure_ad_sso_metadata_link_import.png)

## Troubleshooting 

This is a possible error that may occur

![azure_ad_possible_error](./Images/AzureAD/azure_ad_possible_error.png)

To fix the error, the users of the Team need to be added to the Application

![azure_ad_empty_user](./Images/AzureAD/azure_ad_empty_user.png)

# Identify Configuration

## Identity Provider

Create a new Identity Provider and only enable applications that are allowed to log in with the new IdP.

![enable_applications](./Images/AzureAD/enable_applications.png)

Import the Azure AD metadata connection.

![upload_metadata](./Images/AzureAD/upload_metadata.png)

Specify the domain name to login with Azure AD Idp. _(E.g: globeteam.com)_

![email_domain](./Images/AzureAD/email_domain.png)

Configure the _Interceptor_

![enable_interceptor](./Images/AzureAD/enable_interceptor.png)

![interceptor_settings](./Images/AzureAD/interceptor_settings.png)

Configure the _Claim rules_. See [Claim Transformation](#claim-transformation)

## Claim Transformation

The purpose of claim transformation is to map Azure AD claims to the corresponding DMP Identity.

Create a new claim transformation

![claim_transformation](./Images/AzureAD/claim_transformation.png)

In the _Settings_ tab, include the following details in the configuration

![claim_transformation_settings](./Images/AzureAD/claim_transformation_settings.png)

Configure the Claim Transformation in the _Claim Rules_ tab of the Identity Provider created earlier

![claim_rules](./Images/AzureAD/claim_rules.png)

Try to log in.


