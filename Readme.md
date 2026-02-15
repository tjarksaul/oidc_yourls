
# OIDC OAuth2 Plugin for YOURLS

This plugin provides OpenID Connect (OIDC) and OAuth2 authentication integration for YOURLS,
allowing users to authenticate using any OAuth2/OIDC provider instead of traditional YOURLS authentication.

## Features

- **Generic OAuth2/OIDC Authentication**: Compatible with any OAuth2/OIDC provider (Keycloak, Auth0, Okta, Azure AD, Google, etc.)
- **Flexible Configuration**: Easily configurable for different OAuth2 providers
- **Rate Limiting**: Built-in protection against brute force attacks
- **Token Management**: Automatic token refresh and session handling
- **Security**: PKCE support, secure session management
- **Database Integration**: Stores rate limiting data in YOURLS database

## Installation

1. Extract the plugin files to the `user/plugins/keycloak/` directory in your YOURLS installation
2. Run `composer install` in the plugin directory to install dependencies
3. Enable the plugin in your YOURLS admin panel or by adding it to your configuration

## Configuration Options

The plugin supports configuration through environment variables (recommended) or direct configuration constants.
All settings can be defined in a `.env` file or YOURLS configuration.

### OAuth2 Provider Settings

| Setting | Environment Variable | Required | Description |
|---------|---------------------|----------|-------------|
| Authorization URL | `OIDC_AUTHORIZATION_URL` | Yes | The OAuth2 authorization endpoint URL |
| Token URL | `OIDC_TOKEN_URL` | Yes | The OAuth2 token endpoint URL |
| Resource Owner URL | `OIDC_RESOURCE_OWNER_URL` | Yes | The endpoint to get user information |
| Client ID | `OIDC_CLIENT_ID` | Yes | The OAuth2 client ID |
| Client Secret | `OIDC_CLIENT_SECRET` | Yes | The OAuth2 client secret |
| Redirect URL | `OIDC_REDIRECT_URL` | Yes | The callback URL (typically `https://yourdomain.com/admin/`) |
| Logout URL | `OIDC_LOGOUT_URL` | No | The OAuth2 logout endpoint URL (optional) |
| Scopes | `OIDC_SCOPES` | No | OAuth2 scopes (default: `openid profile email`) |
| Username Claim | `OIDC_USERNAME_CLAIM` | No | The claim field to use for username (default: `preferred_username`, fallback: `username`, `email`) |

### Rate Limiting Settings

| Setting | Environment Variable | Default | Description |
|---------|---------------------|---------|-------------|
| Max Attempts | `OIDC_MAX_AUTH_ATTEMPTS` | 5 | Maximum failed authentication attempts before lockout |
| Lockout Time | `OIDC_AUTH_LOCKOUT_TIME` | 900 | Lockout duration in seconds (900 = 15 minutes) |
| Token Refresh | `OIDC_TOKEN_REFRESH_THRESHOLD` | 300 | Time in seconds before token expiry to refresh (300 = 5 minutes) |

### Security Settings

| Setting | Environment Variable | Default | Description |
|---------|---------------------|---------|-------------|
| Bypass YOURLS Auth | `OIDC_BYPASS_YOURLS_AUTH` | true | Whether to bypass native YOURLS authentication |

## Environment Configuration Examples

### Keycloak

```dotenv
# OIDC Configuration for Keycloak
OIDC_AUTHORIZATION_URL=https://auth.example.com/realms/YourRealm/protocol/openid-connect/auth
OIDC_TOKEN_URL=https://auth.example.com/realms/YourRealm/protocol/openid-connect/token
OIDC_RESOURCE_OWNER_URL=https://auth.example.com/realms/YourRealm/protocol/openid-connect/userinfo
OIDC_LOGOUT_URL=https://auth.example.com/realms/YourRealm/protocol/openid-connect/logout
OIDC_CLIENT_ID=yourls
OIDC_CLIENT_SECRET=your-client-secret-here
OIDC_REDIRECT_URL=https://yourdomain.com/admin/
OIDC_SCOPES=openid profile email
OIDC_USERNAME_CLAIM=preferred_username

# Rate Limiting Configuration
OIDC_MAX_AUTH_ATTEMPTS=5
OIDC_AUTH_LOCKOUT_TIME=900
OIDC_TOKEN_REFRESH_THRESHOLD=300

# Security Settings
OIDC_BYPASS_YOURLS_AUTH=true
```

### Auth0

```dotenv
# OIDC Configuration for Auth0
OIDC_AUTHORIZATION_URL=https://yourdomain.auth0.com/authorize
OIDC_TOKEN_URL=https://yourdomain.auth0.com/oauth/token
OIDC_RESOURCE_OWNER_URL=https://yourdomain.auth0.com/userinfo
OIDC_LOGOUT_URL=https://yourdomain.auth0.com/v2/logout
OIDC_CLIENT_ID=your-client-id
OIDC_CLIENT_SECRET=your-client-secret
OIDC_REDIRECT_URL=https://yourdomain.com/admin/
OIDC_SCOPES=openid profile email
OIDC_USERNAME_CLAIM=email
```

### Okta

```dotenv
# OIDC Configuration for Okta
OIDC_AUTHORIZATION_URL=https://yourdomain.okta.com/oauth2/default/v1/authorize
OIDC_TOKEN_URL=https://yourdomain.okta.com/oauth2/default/v1/token
OIDC_RESOURCE_OWNER_URL=https://yourdomain.okta.com/oauth2/default/v1/userinfo
OIDC_LOGOUT_URL=https://yourdomain.okta.com/oauth2/default/v1/logout
OIDC_CLIENT_ID=your-client-id
OIDC_CLIENT_SECRET=your-client-secret
OIDC_REDIRECT_URL=https://yourdomain.com/admin/
OIDC_SCOPES=openid profile email
```

### Azure AD

```dotenv
# OIDC Configuration for Azure AD
OIDC_AUTHORIZATION_URL=https://login.microsoftonline.com/your-tenant-id/oauth2/v2.0/authorize
OIDC_TOKEN_URL=https://login.microsoftonline.com/your-tenant-id/oauth2/v2.0/token
OIDC_RESOURCE_OWNER_URL=https://graph.microsoft.com/oidc/userinfo
OIDC_LOGOUT_URL=https://login.microsoftonline.com/your-tenant-id/oauth2/v2.0/logout
OIDC_CLIENT_ID=your-client-id
OIDC_CLIENT_SECRET=your-client-secret
OIDC_REDIRECT_URL=https://yourdomain.com/admin/
OIDC_SCOPES=openid profile email
OIDC_USERNAME_CLAIM=email
```


## OAuth2 Provider Configuration

The configuration varies by provider. Here are general guidelines:

1. **Create a new OAuth2/OIDC client** in your provider
2. **Set Client ID** to match `OIDC_CLIENT_ID`
3. **Enable Client Authentication** (for confidential clients)
4. **Set Valid Redirect URIs** to your `OIDC_REDIRECT_URL`
5. **Copy the Client Secret** to use as `OIDC_CLIENT_SECRET`
6. **Configure PKCE** (Proof Key for Code Exchange) if supported - use S256 method
7. **Note the provider's endpoint URLs** for authorization, token, userinfo, and logout

### Required Client Settings (varies by provider)

- **Client Type**: Confidential/Web Application
- **Grant Types**: Authorization Code
- **PKCE**: Enabled (S256 method recommended)
- **Valid Redirect URIs**: Your YOURLS admin URL
- **Allowed Origins**: Your YOURLS domain

## Security Considerations

### Rate Limiting

The plugin automatically creates a database table for tracking failed authentication attempts:

- **IP-based tracking**: Each IP address is tracked separately
- **Progressive lockout**: After reaching max attempts, IP is locked for the configured time
- **Automatic cleanup**: Old records and expired locks are automatically cleaned
- **Reset on success**: Successful authentication clears the attempt counter

### Token Security

- Tokens are handled securely and refreshed automatically
- Session management integrates with YOURLS native sessions
- Configurable refresh threshold which prevents token expiration during active use
- PKCE (Proof Key for Code Exchange) for additional security

## Database Tables

The plugin creates the following table:

```sql
CREATE TABLE `yourls_oidc_rate_limit` (
    `ip` VARCHAR(45) NOT NULL,
    `attempts` INT(11) NOT NULL DEFAULT 0,
    `locked_until` TIMESTAMP NULL DEFAULT NULL,
    `last_attempt` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`ip`),
    KEY `locked_until` (`locked_until`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4
```

## Troubleshooting

### Common Issues
1. **"Client not found" error**
    - Verify `OIDC_CLIENT_ID` matches the client ID in your OAuth2 provider
    - Ensure the client is enabled in your provider

2. **"Invalid redirect URI" error**
    - Check that `OIDC_REDIRECT_URL` matches exactly with the provider's client settings
    - Ensure the URL includes the protocol (https://)

3. **"Unable to retrieve username" error**
    - Check that `OIDC_USERNAME_CLAIM` matches a claim in your provider's userinfo response
    - Try using `email` or `username` as fallback values

4. **Rate limiting not working**
    - Verify database permissions allow table creation
    - Check that the rate limit constants are properly defined

5. **Authentication loop**
    - Confirm `OIDC_BYPASS_YOURLS_AUTH` is set to `true`
    - Verify session handling is working correctly
    - Check that all required OAuth2 endpoint URLs are correct

### Debugging
Enable debugging by checking YOURLS error logs and your OAuth2 provider's logs. The plugin respects YOURLS debugging settings.

## Dependencies
- **PHP**: >= 7.4
- **YOURLS**: >= 1.8
- **Composer packages**:
    - `league/oauth2-client`

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for full license text.

## Support
For issues and feature requests, please refer to your YOURLS plugin documentation or contact your system administrator.