In the login flow of BS2, there are two separate flows for it: Local IdP and NemLogin.

# High level

At a high level, Local IdP and NemLog-in are similar.

```mermaid
 sequenceDiagram
    autonumber
    participant Application
    participant Main Identify
    participant BS2 API
    participant Proxy Identify
    participant NemLog-in3/LocalIdp

    Application->> Main Identify: Request

    alt Not contain whr:email
        Main Identify ->> Main Identify: Show HRD page 
    end


    Main Identify ->> Main Identify: Build Auth Request
    Main Identify ->> Proxy Identify: Auth Request
    Proxy Identify ->> Proxy Identify: Build AuthnRequest with an Extension (when applicable)
    Proxy Identify ->> NemLog-in3/LocalIdp: Request
    NemLog-in3/LocalIdp -->> Proxy Identify: Response
    Proxy Identify -->> Main Identify: Response 

    rect rgb(191, 223, 255)
    note right of Main Identify: Upstream Interceptor
    Main Identify ->> BS2 API: Query App, Org and User, Create User
    BS2 API -->> Main Identify: Response
    end

    rect rgb(191, 223, 255)
    note right of Main Identify: Downstream Interceptor
    Main Identify ->> BS2 API: Query App and User roles for app
    BS2 API -->> Main Identify: Response
    end

    Main Identify->>Main Identify:  Claims tranformation
    Main Identify-->>Application: Response
```
# Interceptor login flow

The difference between Local IdP and NemLog-in lies in the Upstream Interceptor, while the Downstream Interceptor remains the same.

## Upstream interceptor

### NemLog-in
 
```mermaid
sequenceDiagram
    autonumber
    participant Main Identify
    participant BS2 API

    rect rgb(191, 223, 255)
        note right of Main Identify: Upstream Interceptor
        Main Identify ->> Main Identify: Check token contain CVR
        alt Contain CVR
            rect rgb(56, 223, 255)
                alt CVR match IDP
                    Main Identify ->> BS2 API: Check exist CVR in BS2
                    BS2 API -->> Main Identify: Response check CVR
                    rect rgb(56, 195, 255)
                        alt CVR exists
                            Main Identify ->> BS2 API: Check exist account
                            BS2 API -->> Main Identify: Response check exist account
                            rect rgb(56, 195, 126)
                                alt Account exists
                                    Main Identify ->> BS2 API: Update {first, last} attributes on account in BS
                                    Main Identify ->> Main Identify: Set claim set to {ID} from BS
                                else 
                                    Main Identify ->> Main Identify: Ask user for email address page
                                    rect rgb(255, 204, 255)
                                        alt Email exists in account
                                            Main Identify ->> Main Identify: Link with account pending email verification              
                                        else 
                                            rect rgb(238, 26, 26)
                                                break when Error Page
                                                    Main Identify ->> Main Identify: Error (login with local IdP)
                                                end
                                            end
                                        end 
                                    end    
                                end
                            end
                        else 
                            rect rgb(56, 195, 126)
                                Main Identify ->> Main Identify: Go to step 13             
                            end
                        end
                    end
                else 
                    rect rgb(238, 26, 26)
                        break when Error Page
                            Main Identify ->> Main Identify: Error Page
                        end
                    end
                end
            end
        else
            rect rgb(56, 223, 255)
                Main Identify ->> BS2 API: Check existing account
                BS2 API -->> Main Identify: Response check existing account
                rect rgb(56, 195, 255)
                    alt Account exists
                        Main Identify ->> Main Identify: Verify account
                        rect rgb(56, 195, 126)
                            alt Account verify 
                                Main Identify ->> Main Identify: Go to step 6
                            else 
                                rect rgb(238, 26, 26)
                                    break when Error Page
                                        Main Identify ->> Main Identify: Error (Resend)
                                    end
                                end
                            end
                        end
                    else 
                        Main Identify ->> Main Identify: Check CVR
                        rect rgb(56, 195, 126)
                            alt CVR valid
                                Main Identify ->> BS2 API: Check CVR in BS2
                                BS2 API ->> Main Identify: Response check CVR in BS2
                                rect rgb(255, 204, 255)
                                    alt CVR in BS2 valid
                                        rect rgb(238, 26, 26)
                                            break when Error Page
                                                Main Identify ->> Main Identify: Error (invalid state)
                                            end
                                        end
                                    else
                                        Main Identify ->> Main Identify: Go to step 23
                                    end
                                end
                            else 
                                Main Identify ->> Main Identify: Ask user for email address page
                                rect rgb(255, 204, 255)
                                    alt Email for existing account
                                        Main Identify ->> BS2 API: NemLog-In account linking              
                                        BS2 API -->> Main Identify: Response NemLog-In account Linking
                                    else 
                                        Main Identify ->> BS2 API: Create account in BS2
                                        BS2 API -->> Main Identify: Response      
                                    end 
                                end

                                Main Identify ->> Main Identify: Check the response
                                rect rgb(255, 204, 255)
                                    alt Response success
                                        Main Identify ->> Main Identify: Account created Information page              
                                    else 
                                        rect rgb(238, 26, 26)
                                            break when Error Page
                                                Main Identify ->> Main Identify: Error Page
                                            end
                                        end
                                    end      
                                end 
                            end                     
                        end
                    end
                end
            end
        end
    end
```

### Local Idp

```mermaid
sequenceDiagram
    autonumber
    participant Main Identify
    participant BS2 API

    rect rgb(191, 223, 255)
        note right of Main Identify: Upstream Interceptor
        Main Identify ->> Main Identify: Check token contain CVR
        alt Contain CVR
            rect rgb(56, 223, 255)
                alt CVR match IDP
                    Main Identify ->> BS2 API: Check exist CVR in BS2
                    BS2 API -->> Main Identify: Response check CVR
                    rect rgb(56, 195, 255)
                        alt CVR is exists
                            Main Identify ->> BS2 API: Check exist account
                            BS2 API -->> Main Identify: Response check exist account
                            rect rgb(56, 195, 126)
                                alt Account is exists
                                    Main Identify ->> BS2 API: Update {first, last} attributes on account in BS
                                    Main Identify ->> Main Identify: Set claim set to {ID} from BS
                                else
                                    Main Identify ->> BS2 API: Create account in BS2
                                    BS2 API -->> Main Identify: Response      
                                    Main Identify ->> Main Identify: Check the response
                                    rect rgb(255, 204, 255)
                                        alt Response success
                                            Main Identify ->> Main Identify: Account created Information page              
                                        else
                                            rect rgb(238, 26, 26)
                                                break when Error Page
                                                    Main Identify ->> Main Identify: Error Page
                                                end
                                            end
                                        end      
                                    end            
                                end
                            end
                        else
                            rect rgb(56, 195, 126)
                                Main Identify ->> Main Identify: Go to step 4
                            end
                        end
                    end
                else
                    rect rgb(238, 26, 26)
                        break when Error Page
                            Main Identify ->> Main Identify: Error Page
                        end
                    end
                end
            end
        else
            rect rgb(238, 26, 26)
                break when Error Page
                    Main Identify ->> Main Identify: Error Page
                end
            end
        end
    end
```

## Downstream interceptor

```mermaid
sequenceDiagram
    autonumber
    participant Main Identify
    participant BS2 API

    rect rgb(191, 223, 255)
        note right of Main Identify: Downstream Interceptor
        Main Identify ->> Main Identify: Check app require roles
        rect rgb(56, 223, 255)
            alt require
                Main Identify ->> BS2 API: Check role assignments for application
                BS2 API -->> Main Identify: Response

                rect rgb(56, 195, 255)
                    alt No role assignments
                        Main Identify ->> Main Identify: check is BS2
                        rect rgb(56, 195, 126)
                            alt is BS2
                                Main Identify ->> Main Identify: Go to step 14
                            else 
                                rect rgb(238, 26, 26)
                                    break when Error Page
                                        Main Identify ->> Main Identify: 'Missing role' error page
                                    end
                                end
                            end
                        end
                    else 
                        Main Identify ->> BS2 API: Has multiple role-org assignments?
                        BS2 API -->> Main Identify: Response
                        rect rgb(56, 195, 126)
                            alt is has multiple role-org assignments
                                Main Identify ->> Main Identify: Ask user for which org to proceed with
                                Main Identify ->> Main Identify: Set CVR to user selection
                            else 
                                Main Identify ->> Main Identify: Set CVR to org
                            end

                            Main Identify ->> BS2 API: Get role assignments from BS{ID, CVR, app_id}
                            BS2 API -->> Main Identify: Response
                        end
                    end
                end
            end
        end

        Main Identify ->> Main Identify: Filter duplicate roles
        Main Identify ->> Main Identify: Issue token
    end
```