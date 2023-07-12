## Prerequisite
**Authentication & Authorization**
BS2 External API based on 2 below claims to authorize the endpoint

| Type | Usage |
| ------ | ------ |
| vat | The organization of request user |
| role | **brugerstyring_reader**: access the BS2 External API to obtain data their organization (GET) |
|      | **brugerstyring_local_admin**: access the BS2 External API to CRUD data (GET, POST, PUT, DELETE) |

**BS2 External API endpoints**

| Environment | Endpoint | Swagger | 
| ------ | ------ | ------ |
| UDV | https://b0802-udv-external-backend-app.azurewebsites.net | https://b0802-udv-external-backend-app.azurewebsites.net/swagger/index.html |
| TEST | https://b0802-test-external-backend-app.azurewebsites.net | https://b0802-udv-external-backend-app.azurewebsites.net/swagger/index.html |
| PROD | https://b0802-prod-external-backend-app.azurewebsites.net | https://b0802-udv-external-backend-app.azurewebsites.net/swagger/index.html |

##How to use Provisioning API
### 1. Postman (client credentials flow)

Download Postman file [BS2ProvisioningAPI.postman_collection.json](https://github.com/danmarksmiljoeportal/brugerstyring/blob/main/PostmanFile/BS2ProvisioningAPI.postman_collection.json) and import it into your Postman application.

Select **Collection -> Variables**. The Variables dialog box will appear, displaying the configuration variables for the collection.
![variables collection](https://github.com/danmarksmiljoeportal/brugerstyring/blob/main/Images/ProvisioningAPI/variables_collection.png)

#### Get access token from the dedicated connection (with client secret) on Identify with static claim rules.



