# Entra authentication for Azure Static Web Apps

This guide walks you through configuring a custom identity provider for a Static Web App to restrict access to your organization's users only.

## 1. Create an app registration

Go to [App registrations](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/RegisteredApps) page in Entra. Click **New Registration**. Check that supported account types is set to _Accounts in this organizational directory only_. Select a name for your registration and click **Register**.

## 2. Configure platforms

### 2.1 Redirect URIs

Navigate to your App Registration and go to **Authentication** blade. Under _Platform configurations_, click **Add a platform**. 

Select Web platform. Set a redirect URI to _https://yourstaticwebappurl.azurestaticapps.net/.auth/login/aad/callback_. If you want to test your authentication locally with [Static Web Apps CLI](https://azure.github.io/static-web-apps-cli/), add another redirect URI to _https://localhost:4280/.auth/login/aad/callback_. Then click **Configure**.

![Redirects configuration screenshot](redirects.png)

### 2.2 Implicit grant and hybrid flows

The authorization endpoint needs to be able to issue access tokens for the app. This guide assumes using the default Azure authentication flow (no MSAL), only access tokens need to be enabled. Select them and click **Save**.

![Tokens configuration screenshot](tokens.png)

## 3. API permissions

Go to API permissions view in your app registration. Click **Add a permission** -> Microsoft Graph -> Delegated permissions -> Search for _User.Read_ and select it. Click **Add permissions**. The result should look like this:

![Permissions configuration screenshot](permissions.png)

## 4. Create a client secret

Go to Certificates & secrets in your app registration. Select **New client secret**. Set a description and expiry, and click **Add**. Copy the secret value for use in the next step.

## 5. Configure the Static Web App

### 5.1 Set environment variables

Navigate to your Static Web App -> Environment Variables. Set two client variables:

- AZURE_CLIENT_ID (the client id of your app registration)
- AZURE_CLIENT_SECRET (value of the secret created in the previous step)

Click **Apply**.

## 5.2 staticwebapp.config.json

In your staticwebapp.config.json, set the following properties:

```
"auth": {
            "identityProviders": {
                "azureActiveDirectory": {
                    "registration": {
                        "openIdIssuer": "https://login.microsoftonline.com/{your_tenant_id}/v2.0",
                        "clientIdSettingName": "AZURE_CLIENT_ID",
                        "clientSecretSettingName": "AZURE_CLIENT_SECRET"
                    }
                }
            }
        },
"routes": [
		{
			"route": "/logout",
			"statusCode": 302,
			"redirect": "/.auth/logout"
		},
		{
			"route": "/*",
			"allowedRoles": ["authenticated"]
		}
	],
"responseOverrides": {
		"401": {
			"statusCode": 302,
			"redirect": "/.auth/login/aad"
		}
	}  
```

Insert your tenant id. Set routes and response overrides per your use case, these are just working defaults.

Run the configuration either locally or in Azure and verify you're able to login.

### Links

- [Add roles to your app](https://docs.azure.cn/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [App registration quickstart](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app)