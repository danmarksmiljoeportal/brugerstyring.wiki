## Prerequisite
**Postman Collection**
- Download the file [BS2-Test-Provision-API](https://github.com/danmarksmiljoeportal/brugerstyring/blob/main/PostmanFile/BS2-Test-Provision-API%20v1.0.postman_collection.json) and import it into your Postman application.

**Authentication & Authorization**

To authenticate and authorize access to the BS2 External API, it relies on the two claims mentioned below in order to authorize the endpoint.

| Type | Usage |
| ------ | ------ |
| vat | The organization of request user |
| role | **brugerstyring_reader**: access the BS2 External API and retrieve data for their organization |
|      | **brugerstyring_local_admin**: access the BS2 External API and add or remove user,  roles assigned to users within their organization |

**BS2 External API endpoints**

| Environment | Endpoint | Swagger | 
| ------ | ------ | ------ |
| UDV | https://b0802-udv-external-backend-app.azurewebsites.net | https://b0802-udv-external-backend-app.azurewebsites.net/swagger/index.html |
| TEST | https://b0802-test-external-backend-app.azurewebsites.net | https://b0802-test-external-backend-app.azurewebsites.net/swagger/index.html |
| PROD | https://b0802-prod-external-backend-app.azurewebsites.net | https://b0802-prod-external-backend-app.azurewebsites.net/swagger/index.html |

## Test Provisioning API using Postman
- Import the collection into Postman
- What will be tested:

![image](https://github.com/danmarksmiljoeportal/brugerstyring/assets/136180193/8351f4ee-1abe-494d-bc74-2ea66190d69e)

### Set Collection Variables

![image](https://github.com/danmarksmiljoeportal/brugerstyring/assets/136180193/f2558ca2-b3f2-4824-851e-45a10bc953e7)

| Variable | Description |
| ------ | ------ |
| BASE_URL | The base URL of testing, you may select one of URL for UDV, TEST, PROD from above table |
| IDP_URL | URL of IDP to authenticate and authorize, currently we have TEST and PRO environment |
| **IDP_client_id** | Enter your client_id to connect to IDP. Ensure that the client_id has brugerstyring_local_admin role |
| **IDP_client_secret** | Enter your client_secret to connect to IDP |
| IDP_grant_type | Default is `client_credentials` |
| Email_Prefix | Prefix that will be appended to email address, so that in case there is dirty data after test, we may base on this value to cleanup |

### Run The Test

- Select the collection and click on Run

![image](https://github.com/danmarksmiljoeportal/brugerstyring/assets/136180193/e5695c88-d7f7-4ab5-a81a-5adaafb7c6ea)

![image](https://github.com/danmarksmiljoeportal/brugerstyring/assets/136180193/34222c68-419c-4e30-bc85-9ebc8361c66d)

### Verify Test Result

![image](https://github.com/danmarksmiljoeportal/brugerstyring/assets/136180193/6682e5f4-5299-4eb5-bc45-3179aa7ee566)

## Technical Notes
- The test will create new data into database and it's expected that the test data will be cleared after the test run
- The test cases will create temporary variables and they will be cleaned up after the test finish

