Sign in with an organizational account through OpenID Connect (OIDC), for example with Keycloak.
Administrators manage the available sign-in options in [Identity Providers](identity-providers).

## Single Identity Provider

When one provider is enabled, the sign-in button takes you directly to that provider.

### Light
![login-view light](light-screenshots/login-view.png)

### Dark
![login-view dark](dark-screenshots/login-view.png)

## Multiple Identity Providers

When several providers are enabled, select the identity provider before signing in.

### Light
![Login with multiple identity providers in light mode](light-screenshots/login-multiple-providers.png)

### Dark
![Login with multiple identity providers in dark mode](dark-screenshots/login-multiple-providers.png)

## No Enabled Identity Provider

The login page explains when no sign-in provider is available and displays a setup link.
If a recovery account is configured, its sign-in link is also available.

### Light
![Login without an enabled identity provider in light mode](light-screenshots/login-no-providers.png)

### Dark
![Login without an enabled identity provider in dark mode](dark-screenshots/login-no-providers.png)

## Account Recovery

The separate recovery form provides restricted access for recovering the server's authentication configuration.
It uses the configured recovery account rather than an external identity provider.

### Light
![Account recovery sign-in in light mode](light-screenshots/recovery-view.png)

### Dark
![Account recovery sign-in in dark mode](dark-screenshots/recovery-view.png)
