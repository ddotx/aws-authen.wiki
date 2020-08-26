### Custom user flows using Lambda triggers

| Category                   | Lambda trigger                 | Scenarios                                                      |
| -------------------------- | ------------------------------ | -------------------------------------------------------------- |
| Custom authentication flow | Define auth challenge          | Determines the next challenge in a custom auth flow            |
|                            | Create auth challenge          | Creates a challenge in a custom auth flow                      |
|                            | Verify auth challenge response | Determines whether a response in correct in a custom auth flow |
| Authentication events      | Pre-authentication             | Custom validation to accept or deny the sign-in request        |
|                            | Post-authentication            | Event logging for custom analytics                             |
|                            | Pre-token generation           | Customize claims in the ID token                               |
| Sign-up                    | Pre-sign-up                    | Custom validation to accept or deny the sign-up request        |
|                            | Post-confirmation              | Custom welcome messages or event logging for custom analytics  |
|                            | Migration                      | Migrate users and retain existing passwords                    |
| Messages                   | Custom message                 | Advanced customization and localization of messages            |


### User pool tokens

| Identity Token                                                   | Access Token                                | Refresh Token                                                    |
| ---------------------------------------------------------------- | ------------------------------------------- | ---------------------------------------------------------------- |
| - JWT                                                            | - JWT                                       | - Opaque blob                                                    |
| - Can be used for authentication                                 | - Used to authorize requests including APIs | - Used to get new Id and Access tokens without re-authenticating |
| - Includes user profile information (Attributes, Cognito groups) | - Includes OAuth scopes, Cognito groups     |                                                                  |
| - Expires in 1 hour                                              | - Expires in 1 hour                         | - Expiration configurable from 1 day to 10 years                 |


### Token payload
- Standard claims (User Pool, App Client ID, Expiration, Identity info, Scopes)
- Amazon Cognito claims (cognito:group:xxx)
- Custom claims (custom:xxx)

### Difference 
| Cognito User Pools                                     | Cognito Identity Pools                                           |
| ------------------------------------------------------ | ---------------------------------------------------------------- |
| - Managed user directory                               | - Vends temporary AWS credentials                                |
| - Provides profiles to manage users                    | - Supports authenticated and unauthenticated IAM roles           |
| - Sign-up and sign-in user flows                       | - Supports rules to map users to different IAM roles using group |
| - Provides OpenID Connect and OAuth2.0 standard tokens |                                                                  |
| - Priced per monthly active user                       | - Free                                                           |

### Key
- **Amazon Cognito user pools** is a managed user directory that can be used in your applications for sign-up and sign-in user flows
- User flows can be customized according to your business requirements using **Lambda triggers**
- Amazon Cognito issues out standard ***JSON Web Tokens*** that contain information that can be used for authentication and authorization
- API Gateway has native integration that allows for authorization using Amazon Cognito user pool, IAM and Lambda authorizers
- **Amazon Cognito identity pools** allows your application end users to obtain temporary AWS credentials

