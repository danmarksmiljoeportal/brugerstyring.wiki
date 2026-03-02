## Prerequisite
**Authentication & Authorization**

To authenticate and authorize access to the BS2 External API, it relies on the two claims mentioned below in order to authorize the endpoint.

| Type | Usage |
| ------ | ------ |
| vat | The organization of request user |
| role | **brugerstyring_reader**: access the BS2 External API and retrieve data for their organization |
|      | **brugerstyring_local_admin**: access the BS2 External API and add or remove user,  roles assigned to users within their organization |

**BS2 External API endpoints**

| Environment | IdP | Endpoint | Swagger | 
| ------ | ------ | ------ | ----- |
| TEST | https://log-in.test.miljoeportal.dk | https://test.brugerstyring.dk/external/api/ | https://test.brugerstyring.dk/external/api/swagger/index.html |
| PROD | https://log-in.miljoeportal.dk | https://brugerstyring.dk/external/api/ | https://brugerstyring.dk/external/api/swagger/index.html |

## How to use Provisioning API
### 1. Postman (client credentials flow)

Download the file [BS2ProvisioningAPI.postman_collection.json](./PostmanFile/BS2ProvisioningAPI.postman_collection.json) and import it into your Postman application.

Select **Collection -> Variables**. The Variables dialog box will appear, displaying the configuration variables for the collection.

![variables_collection](./Images/ProvisioningAPI/variables_collection.png)

#### a. Get an access token using OAuth client credentials grant

Edit the values of **client_id** and **client_secret** with the provided credentials. After editing, make sure to save the changes by pressing Ctrl + S (or Command + S on Mac) to save the updated configuration.

![edit_clientid_client_secret](./Images/ProvisioningAPI/edit_clientid_client_secret.png)

Select the request **GET Access token**, in the URL and Body tab, your variable config in Collection will use in it. Click **Send** to get **access_token**

![call_oauthCC_success](./Images/ProvisioningAPI/call_oauthCC_success.png)

Copy the **access_token** above and paste it into the **access_token** variable in your collection

![edit_access_token](./Images/ProvisioningAPI/edit_access_token.png)

We can call method to BS2 External API endpoints with Authorization header as below

![header_accestoken](./Images/ProvisioningAPI/header_accestoken.png)

**curl**

``` 
curl --location 'https://log-in.test.miljoeportal.dk/runtime/oauth2/token.idp' \
--header 'content-type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=client_credentials' \
--data-urlencode 'client_id=test_client_id' \
--data-urlencode 'client_secret=test_client_secret'
```

#### b. Creating a single user

![create_user_api](./Images/ProvisioningAPI/create_user_api.png)

**curl**

``` 
curl --location 'https://brugerstyring.test.miljoeportal.dk/external/api/users' \
--header 'content-type: application/json' \
--header 'Authorization: Bearer IeAYstA2HybQW3luZtO5zGvlfYhFPMlEb_91weEDdoA' \
--header 'Cookie: ARRAffinity=40fc15413fa8d173064167bbda383f5287d379b2d61b3ef3bd108f33e8f6768b; ARRAffinitySameSite=40fc15413fa8d173064167bbda383f5287d379b2d61b3ef3bd108f33e8f6768b' \
--data-raw '{
    "users": [
        {
            "email": "testxx@gmail.com",
            "firstName": "IT",
            "lastName": "Test",
            "externalUserId": "12332456"
        }
    ]
}'
```

**Sequence diagram**

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API Layer
    participant Application Layer
    participant Persistence Layer

    Client->> API Layer: POST /users

    API Layer ->> API Layer: Check permission <br/>Resolve IUserService.CreateUser <br/> 

    API Layer ->> Application Layer: CreateUser()
    Application Layer ->> Application Layer: Validate CVR <br/> Validate model<br/> 
    Application Layer ->> Persistence Layer: CreateUser()
    Persistence Layer -->> Application Layer: Response
    Application Layer -->>  API Layer: Response
    API Layer -->> Client: Response
```

**Sample C# source code**

``` C#
//Model
public class CreateOrganizationUserCommand
{
    public string Email { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string ExternalUserId { get; set; }
}

public class CreateOrganizationUsersCommand
{
    public IList<CreateOrganizationUserCommand> Users { get; set; }
}

public class UserView
{
    public Guid Id { get; set; }
    public Guid OrganizationId { get; set; }
    public string Email { get; set; }
    public string Firstname { get; set; }
    public string Lastname { get; set; }
    public string Description { get; set; }
}

public class ErrorResponse
{
    public int StatusCode { get; set; }
    public string ErrorMessage { get; set; }
}

//Action
public async Task CreateUser()
{

    try
    {
        string baseURL = "https://brugerstyring.test.miljoeportal.dk/external/api";
        string accessToken = "{{your_access_token}}";

        HttpClient httpClient = new HttpClient();
        httpClient.BaseAddress = new Uri(baseURL);
        httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
        httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);

        var request = new CreateOrganizationUsersCommand
        {
            Users = new List<CreateOrganizationUserCommand>()
            {
                new CreateOrganizationUserCommand()
                {
                    Email = "testuser@gmail.com",
                    ExternalUserId = "123456",
                    FirstName = "Test",
                    LastName = "Test",
                }
            }
        };

        var jsonRequest = JsonConvert.SerializeObject(request);
        var httpContent = new StringContent(jsonRequest, Encoding.UTF8, "application/json");

        HttpResponseMessage response = await httpClient.PostAsync("/users", httpContent);
        var responseContent = await response.Content.ReadAsStringAsync();

        if (response.IsSuccessStatusCode)
        {
            var result = JsonConvert.DeserializeObject<List<UserView>>(responseContent);
        }
        else
        {
            var resultError = JsonConvert.DeserializeObject<ErrorResponse>(responseContent);
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine("An error occurred: " + ex);
    }
}
```

#### c. Add role assignments to an user

Adds one or more role-assignments to a specific user within the caller's organization. This is an additive operation — nothing is removed.

**Behavior**

•	Only roles that are delegated to or owned by the caller's organization (resolved from the CVR claim in the token) can be assigned.
•	Existing role-assignments are never removed. Use PUT if a full replacement is needed.
•	If the role is already assigned to the user within the caller's organization, the operation performs an upsert — only the ExpirationTime is updated.
•	If the role is already assigned with the same expiration time, the call is a no-op for that entry.
•	On-behalf-of (OBO) role-assignments — role-assignments belonging to other organizations — are never touched.
•	ExpirationTime must be in the future if provided.

**curl**

``` 
curl --location --request POST 'https://brugerstyring.test.miljoeportal.dk/external/api/users/1231456/role-assignments' \
--header 'content-type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6Il9YSkp6U210aHBlTXFydHdLZEZ6UFNjSnlNNCIsIng1dCI6Il9YSkp6U210aHBlTXFydHdLZEZ6UFNjSnlNNCIsInR5cCI6IkpXVCJ9MjUJE-_NPrl3PGE0p4tNQgFpMsCni--V7kBoEJjiEPXs_Aorq2FWRW_jRjQJU-A6vjTo9eR3Mbc1oYGkpis5gQ-kJupbYggbgVk1t9Ri8bvUr467CPRflh8bmirO-WOHztpraC66LwQEOFCORCJjKzhSm1hB9XfOmH0-Bg_Q1HIfO-nnV7GrcNoGBP3w0hyHK-U7LXR00_wfv0Pom4-TDeBeYA_g' \
--data '{
    "userRoleAssignments": [
        {
            "roleId": "75556FEF-C910-4E1D-A9C0-B89BAFD5272B",
            "expirationTime": "2023-07-13T19:23:11.794Z"
        }
    ]
}'
```

**Sequence diagram**

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API Layer
    participant Application Layer
    participant Persistence Layer

    Client->> API Layer: POST /users/{externalUserId}/role-assignments

    API Layer ->> API Layer: Check permission <br/>Resolve IUserService.AddUserRoleAssignments <br/> 

    API Layer ->> Application Layer: AddUserRoleAssignments()
    Application Layer ->> Application Layer: Validate CVR <br/> Validate model<br/> 
    Application Layer ->> Persistence Layer: AddUserRoleAssignments()
    Persistence Layer -->> Application Layer: Response
    Application Layer -->>  API Layer: Response
    API Layer -->> Client: Response
```

**Sample C# source code**

``` C#
//Model
public class AddUserRoleAssignmentsCommand
{
    public IList<AddUserRoleAssignmentCommand> UserRoleAssignments { get; set; } = null!;
}

public class AddUserRoleAssignmentCommand
{
    public Guid RoleId { get; set; }

    public DateTime? ExpirationTime { get; set; }
}

public class UserRoleAssignmentView
{
    public RoleView Role { get; set; }
    public DateTime? ExpirationTime { get; set; }
}

public class RoleView
{
    public Guid Id { get; set; }
    public string Attribute { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public Guid ApplicationId { get; set; }
    public Guid? OrganizationId { get; set; }
    public string? OrganizationName { get; set; }
}

public class ErrorResponse
{
    public int StatusCode { get; set; }
    public string ErrorMessage { get; set; }
}

//Action
public async Task AddRoleAssignment()
{
    try
    {
        string baseURL = "https://brugerstyring.test.miljoeportal.dk/external/api";
        string accessToken = "{{your_access_token}}";

        HttpClient httpClient = new HttpClient();
        httpClient.BaseAddress = new Uri(baseURL);
        httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
        httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);

        string externalUserId = "{{external_user_id}}";

        var request = new AddUserRoleAssignmentsCommand
        {
            UserRoleAssignments = new List<AddUserRoleAssignmentCommand>()
            {
                new AddUserRoleAssignmentCommand
                {
                    RoleId = new Guid("75556FEF-C910-4E1D-A9C0-B89BAFD5272B"),
                    ExpirationTime = DateTime.UtcNow.AddHours(1)
                },
            }
        };

        var jsonRequest = JsonConvert.SerializeObject(request);
        var httpContent = new StringContent(jsonRequest, Encoding.UTF8, "application/json");

        HttpResponseMessage response = await httpClient.PostAsync($"/users/{externalUserId}/role-assignments", httpContent);
        var responseContent = await response.Content.ReadAsStringAsync();

        if (response.IsSuccessStatusCode)
        {
            var result = JsonConvert.DeserializeObject<List<UserRoleAssignmentView>>(responseContent);
        }
        else
        {
            var resultError = JsonConvert.DeserializeObject<ErrorResponse>(responseContent);
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine("An error occurred: " + ex);
    }
}
```

#### d. Update role assignments for an user

Performs a full replacement of a user's role-assignments within the caller's organization. All existing role-assignments in the caller's organization are deleted and replaced with the provided list. OBO role-assignments in other organizations are not affected by this operation.

![assign_role_api](./Images/ProvisioningAPI/assign_role_api.png)

**curl**

``` 
curl --location --request PUT 'https://brugerstyring.test.miljoeportal.dk/external/api/users/1231456/role-assignments' \
--header 'content-type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6Il9YSkp6U210aHBlTXFydHdLZEZ6UFNjSnlNNCIsIng1dCI6Il9YSkp6U210aHBlTXFydHdLZEZ6UFNjSnlNNCIsInR5cCI6IkpXVCJ9MjUJE-_NPrl3PGE0p4tNQgFpMsCni--V7kBoEJjiEPXs_Aorq2FWRW_jRjQJU-A6vjTo9eR3Mbc1oYGkpis5gQ-kJupbYggbgVk1t9Ri8bvUr467CPRflh8bmirO-WOHztpraC66LwQEOFCORCJjKzhSm1hB9XfOmH0-Bg_Q1HIfO-nnV7GrcNoGBP3w0hyHK-U7LXR00_wfv0Pom4-TDeBeYA_g' \
--data '{
    "userRoleAssignments": [
        {
            "roleId": "75556FEF-C910-4E1D-A9C0-B89BAFD5272B",
            "expirationTime": "2023-07-13T19:23:11.794Z"
        }
    ]
}'
```

**Sequence diagram**

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API Layer
    participant Application Layer
    participant Persistence Layer

    Client->> API Layer: PUT /users/{externalUserId}/role-assignments

    API Layer ->> API Layer: Check permission <br/>Resolve IUserService.UpdateUserRoleAssignments <br/> 

    API Layer ->> Application Layer: UpdateUserRoleAssignments()
    Application Layer ->> Application Layer: Validate CVR <br/> Validate model<br/> 
    Application Layer ->> Persistence Layer: UpdateUserRoleAssignments()
    Persistence Layer -->> Application Layer: Response
    Application Layer -->>  API Layer: Response
    API Layer -->> Client: Response
```

**Sample C# source code**

``` C#
//Model
public class UpdateUserRoleAssignmentsCommand
{
    public IList<UpdateUserRoleAssignmentCommand> UserRoleAssignments { get; set; } = null!;
}

public class UpdateUserRoleAssignmentCommand
{
    public Guid RoleId { get; set; }

    public DateTime? ExpirationTime { get; set; }
}

public class UserRoleAssignmentView
{
    public RoleView Role { get; set; }
    public DateTime? ExpirationTime { get; set; }
}

public class RoleView
{
    public Guid Id { get; set; }
    public string Attribute { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public Guid ApplicationId { get; set; }
    public Guid? OrganizationId { get; set; }
    public string? OrganizationName { get; set; }
}

public class ErrorResponse
{
    public int StatusCode { get; set; }
    public string ErrorMessage { get; set; }
}

//Action
public async Task AssignRoleAssignment()
{
    try
    {
        string baseURL = "https://brugerstyring.test.miljoeportal.dk/external/api";
        string accessToken = "{{your_access_token}}";

        HttpClient httpClient = new HttpClient();
        httpClient.BaseAddress = new Uri(baseURL);
        httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
        httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);

        string externalUserId = "{{external_user_id}}";

        var request = new UpdateUserRoleAssignmentsCommand
        {
            UserRoleAssignments = new List<UpdateUserRoleAssignmentCommand>()
            {
                new UpdateUserRoleAssignmentCommand
                {
                    RoleId = new Guid("75556FEF-C910-4E1D-A9C0-B89BAFD5272B"),
                    ExpirationTime = DateTime.UtcNow.AddHours(1)
                },
            }
        };

        var jsonRequest = JsonConvert.SerializeObject(request);
        var httpContent = new StringContent(jsonRequest, Encoding.UTF8, "application/json");

        HttpResponseMessage response = await httpClient.PutAsync($"/users/{externalUserId}/role-assignments", httpContent);
        var responseContent = await response.Content.ReadAsStringAsync();

        if (response.IsSuccessStatusCode)
        {
            var result = JsonConvert.DeserializeObject<List<UserRoleAssignmentView>>(responseContent);
        }
        else
        {
            var resultError = JsonConvert.DeserializeObject<ErrorResponse>(responseContent);
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine("An error occurred: " + ex);
    }
}
```

#### e. Remove a RA from a user

![remove_role_assignment_user_api](./Images/ProvisioningAPI/remove_role_assignment_user_api.png)

**curl**

``` 
curl --location --request DELETE 'https://brugerstyring.test.miljoeportal.dk/external/api/users/1231456/role-assignments/2AA434E6-8E68-4D35-8981-D3D8C19631D3' \
--header 'content-type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6Il9YSkp6U210aHBlTXFydHdLZEZ6UFNjSnlNNCIsIng1dCI6Il9YSkp6U210aHBlTXFydHdLZEZ6UFNjSnlNNCIsInR5cCI6IkpXVCJ9..MjUJE-_NPrl3PGE0p4tNQgFpMsCni--V7kBoEJjiEPXs_Aorq2FWRW_jRjQJU-A6vjTo9eR3Mbc1oYGkpis5gQ-kJupbYggbgVk1t9Ri8bvUr467CPRflh8bmirO-WOHztpraC66LwQEOFCORCJjKzhSm1hB9XfOmH0-Bg_Q1HIfO-nnV7GrcNoGBP3w0hyHK-U7LXR00_wfv0Pom4-TDeBeYA_g' \
--data ''
```

**Sequence diagram**

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API Layer
    participant Application Layer
    participant Persistence Layer

    Client->> API Layer: DELETE /users/{externalUserId}/role-assignments/{roleId}

    API Layer ->> API Layer: Check permission <br/>Resolve IUserService.RemoveUserRoleAssignments <br/> 

    API Layer ->> Application Layer: RemoveUserRoleAssignments()
    Application Layer ->> Application Layer: Validate CVR <br/> Validate model<br/> 
    Application Layer ->> Persistence Layer: RemoveUserRoleAssignments()
    Persistence Layer -->> Application Layer: Response
    Application Layer -->>  API Layer: Response
    API Layer -->> Client: Response
```

**Sample C# source code**

``` C#
//Model
public class ErrorResponse
{
    public int StatusCode { get; set; }
    public string ErrorMessage { get; set; }
}

//Action
public async Task RemoveRoleAssignment()
{
    try
    {
        string baseURL = "https://brugerstyring.test.miljoeportal.dk/external/api";
        string accessToken = "{{your_access_token}}";

        HttpClient httpClient = new HttpClient();
        httpClient.BaseAddress = new Uri(baseURL);
        httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
        httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);

        string externalUserId = "1231456";
        string roleId = "B9E5FFB1-D960-4441-98E7-98FA86258293";

        HttpResponseMessage response = await httpClient.DeleteAsync($"/users/{externalUserId}/role-assignments/{roleId}");
        var responseContent = await response.Content.ReadAsStringAsync();

        if (response.IsSuccessStatusCode)
        {
            var result = JsonConvert.DeserializeObject<string>(responseContent);
        }
        else
        {
            var resultError = JsonConvert.DeserializeObject<ErrorResponse>(responseContent);
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine("An error occurred: " + ex);
    }
}
```

#### f. Read all available roles

![read_all_available_roles](./Images/ProvisioningAPI/read_all_available_roles.png)

**curl**
```
curl --location 'https://brugerstyring.test.miljoeportal.dk/external/api/roles' \
--header 'content-type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6Il9YSkp6U210aHBlTXFydHdLZEZ6UFNjSnlNNCIsIng1dCI6Il9YSkp6U210aHBlTXFydHdLZEZ6UFNjSnlNNCIsInR5cCI6IkpXVCJ9MjUJEA6vjTo9eR3Mbc1oYGkpis5gQ' \
--header 'Cookie: ARRAffinity=40fc15413fa8d173064167bbda383f5287d379b2d61b3ef3bd108f33e8f6768b; ARRAffinitySameSite=40fc15413fa8d173064167bbda383f5287d379b2d61b3ef3bd108f33e8f6768b' \
--data ''
```

**Sequence diagram**

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API Layer
    participant Application Layer
    participant Persistence Layer

    Client->> API Layer: GET /roles

    API Layer ->> API Layer: Check permission <br/>Resolve IRoleService.ListOrganizationRoles <br/> 

    API Layer ->> Application Layer: ListOrganizationRoles()
    Application Layer ->> Application Layer: Validate CVR <br/> Validate model<br/> 
    Application Layer ->> Persistence Layer: ListOrganizationRoles()
    Persistence Layer -->> Application Layer: Response
    Application Layer -->>  API Layer: Response
    API Layer -->> Client: Response
```

**Sample C# source code**

``` C#
//Model
public class RoleView
{
    public Guid Id { get; set; }
    public string Attribute { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public Guid ApplicationId { get; set; }
    public Guid? OrganizationId { get; set; }
    public string? OrganizationName { get; set; }
}

public class ErrorResponse
{
    public int StatusCode { get; set; }
    public string ErrorMessage { get; set; }
}

//Action
public async Task ReadAllAvailableRoles()
{
    try
    {
        string baseURL = "https://brugerstyring.test.miljoeportal.dk/external/api";
        string accessToken = "{{your_access_token}}";

        HttpClient httpClient = new HttpClient();
        httpClient.BaseAddress = new Uri(baseURL);
        httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
        httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);

        HttpResponseMessage response = await httpClient.GetAsync("/roles");
        var responseContent = await response.Content.ReadAsStringAsync();

        if (response.IsSuccessStatusCode)
        {
            var result = JsonConvert.DeserializeObject<List<RoleView>>(responseContent);
        }
        else
        {
            var resultError = JsonConvert.DeserializeObject<ErrorResponse>(responseContent);
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine("An error occurred: " + ex);
    }
}
```

#### g. Read role assignments of a user

![read_role_assignments_user_api](./Images/ProvisioningAPI/read_role_assignments_user_api.png)

**curl**
```
curl --location 'https://brugerstyring.test.miljoeportal.dk/external/api/users/1231456/role-assignments' \
--header 'content-type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6Il9YSkp6U210aHBlTXFydHdLZEZ6UFNjSnlNNCIsIng1dCI6Il9YSkp6U210aHBlTXFydHdLZEZ6UFNjSnlNNCIsInR5cCI6IkpXVCJ9K-U7LXR00_wfv0Pom4-TDeBeYA_g' \
--data ''
```

**Sequence diagram**

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API Layer
    participant Application Layer
    participant Persistence Layer

    Client->> API Layer: GET /users/{externalUserId}/role-assignments

    API Layer ->> API Layer: Check permission <br/>Resolve IUserService.ListUserRoleAssignments<br/> 

    API Layer ->> Application Layer: ListUserRoleAssignments()
    Application Layer ->> Application Layer: Validate CVR <br/> Validate model<br/> 
    Application Layer ->> Persistence Layer: ListUserRoleAssignments()
    Persistence Layer -->> Application Layer: Response
    Application Layer -->>  API Layer: Response
    API Layer -->> Client: Response
```

**Sample C# source code**

``` C#
//Model
public class UserRoleAssignmentView
{
    public RoleView Role { get; set; }
    public DateTime? ExpirationTime { get; set; }
}

public class RoleView
{
    public Guid Id { get; set; }
    public string Attribute { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public Guid ApplicationId { get; set; }
    public Guid? OrganizationId { get; set; }
    public string? OrganizationName { get; set; }
}

public class ErrorResponse
{
    public int StatusCode { get; set; }
    public string ErrorMessage { get; set; }
}

//Action
public static async Task ListRoleAssignmentForUser()
{
    try
    {
        string baseURL = "https://brugerstyring.test.miljoeportal.dk/external/api";
        string accessToken = "{{your_access_token}}";

        HttpClient httpClient = new HttpClient();
        httpClient.BaseAddress = new Uri(baseURL);
        httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
        httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);
        
        string externalUserId = "1231456";

        HttpResponseMessage response = await httpClient.GetAsync($"/users/{externalUserId}/role-assignments");
        var responseContent = await response.Content.ReadAsStringAsync();

        if (response.IsSuccessStatusCode)
        {
            var result = JsonConvert.DeserializeObject<List<UserRoleAssignmentView>>(responseContent);
        }
        else
        {
            var resultError = JsonConvert.DeserializeObject<ErrorResponse>(responseContent);
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine("An error occurred: " + ex);
    }
}
```
#### h. Full synchronization of role assignments for a user

To synchronize role assignments of a user from your local IAM to the BS2, you can use the `PUT /users/{externalUserId}/role-assignments` endpoint. The endpoint works by deleting all existing role assignments of the user in the context organization before updating new role assignments. Because the list of available roles may have changed since the last synchronization, you can use the `GET /roles` endpoint to [read all available roles](#e-read-all-available-roles) first.

``` mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API Layer
    participant Application Layer
    participant Persistence Layer

    Client->> API Layer: GET /roles

    API Layer ->> API Layer: Check permission <br/>Resolve IRoleService.ListOrganizationRoles <br/> 

    API Layer ->> Application Layer: ListOrganizationRoles()
    Application Layer ->> Application Layer: Validate CVR <br/> Validate model<br/> 
    Application Layer ->> Persistence Layer: ListOrganizationRoles()
    Persistence Layer -->> Application Layer: Response
    Application Layer -->>  API Layer: Response
    API Layer -->> Client: Response

    Client -> Client: Filter available roles matching with the Response

    Client->> API Layer: PUT /users/{externalUserId}/role-assignments

    API Layer ->> API Layer: Check permission <br/>Resolve IUserService.UpdateUserRoleAssignments <br/> 

    API Layer ->> Application Layer: UpdateUserRoleAssignments()
    Application Layer ->> Application Layer: Validate CVR <br/> Validate model<br/> 
    Application Layer ->> Persistence Layer: UpdateUserRoleAssignments()
    Persistence Layer -->> Application Layer: Response
    Application Layer -->>  API Layer: Response
    API Layer -->> Client: Response
```

### 2. Call BS2 External API by Swagger (Code flow)

Go to **BS2 External API swagger**

Sign in by clicking **Authorize** button and input credential information. We are using Identify for authenticating.

![swagger_authen](./Images/ProvisioningAPI/swagger_authen.png)

We can run all endpoints by clicking on **"Try it out"** button

![try_swagger_endpoint](./Images/ProvisioningAPI/try_swagger_endpoint.png)
