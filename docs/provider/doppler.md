![Doppler External Secrets Provider](../pictures/doppler-provider-header.jpg)

## Doppler SecretOps Platform

Sync secrets from the [Doppler SecretOps Platform](https://www.doppler.com/) to Kubernetes using the External Secrets Operator.

## Authentication

Doppler supports two authentication methods:

> **NOTE:** When using a `ClusterSecretStore`, be sure to set `namespace` in `secretRef.dopplerToken` (for token auth) or `serviceAccountRef` (for OIDC auth).

### Service Token Authentication

Doppler [Service Tokens](https://docs.doppler.com/docs/service-tokens) are recommended as they restrict access to a single config.

![Doppler Service Token](../pictures/doppler-service-tokens.png)

> NOTE: Doppler Personal Tokens are also supported. `project` and `config` can be set on the `SecretStore`/`ClusterSecretStore` or specified per `ExternalSecret` via `remoteRef.project` and `remoteRef.config`.

Create the Doppler Token secret by opening the Doppler dashboard and navigating to the desired Project and Config, then create a new Service Token from the **Access** tab:

![Create Doppler Service Token](../pictures/doppler-create-service-token.jpg)

Create the Doppler Token Kubernetes secret with your Service Token value:

```sh
HISTIGNORE='*kubectl*' kubectl create secret generic \
    doppler-token-auth-api \
    --from-literal dopplerToken="dp.st.xxxx"
```

Then to create a generic `SecretStore`:

```yaml
{% include 'doppler-generic-secret-store.yaml' %}
```

### OIDC Authentication

For OIDC authentication, you'll need to configure a Doppler [Service Account Identity](https://docs.doppler.com/docs/service-account-identities) and create a Kubernetes ServiceAccount.

First, create a Kubernetes ServiceAccount:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: doppler-oidc-sa
  namespace: external-secrets
```

Next, create a Doppler Service Account Identity with:
- **Issuer**: Your cluster's OIDC discovery URL
- **Audience**: The resource-specific audience for the SecretStore (`secretStore:<namespace>:<storeName>` or `clusterSecretStore:<storeName>`), e.g. `secretStore:external-secrets:doppler-oidc-sa` or `clusterSecretStore:doppler-auth-api`
- **Subject**: The Kubernetes ServiceAccount (`system:serviceaccount:<serviceAccountNamespace>:<serviceAccountName>`), e.g. `system:serviceaccount:external-secrets:doppler-oidc-sa`

Then configure the SecretStore:

```yaml
{% include 'doppler-oidc-secret-store.yaml' %}
```

### Per-ExternalSecret Project/Config Override

When using OIDC authentication or Personal Tokens, you can specify `project` and `config` per `ExternalSecret` instead of at the `SecretStore` level. This allows a single `ClusterSecretStore` to access multiple Doppler projects/configs, reducing the number of stores needed and API calls made.

This is particularly useful when:
- You have many Doppler projects (e.g., 30+) and want to avoid creating a separate store for each
- Your OIDC token or Personal Token has access to multiple projects/configs
- You want to reduce the number of Doppler API calls by reusing a single authenticated connection

**Example: Single ClusterSecretStore with OIDC accessing multiple projects**

```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: doppler-oidc-store
spec:
  provider:
    doppler:
      auth:
        oidcConfig:
          identity: "00000000-0000-0000-0000-000000000000"
          serviceAccountRef:
            name: doppler-oidc-sa
            namespace: external-secrets
      # No project/config here - will be specified per ExternalSecret
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: project-a-secrets
  namespace: production
spec:
  secretStoreRef:
    kind: ClusterSecretStore
    name: doppler-oidc-store
  data:
    - secretKey: API_KEY
      remoteRef:
        key: API_KEY
        project: project-a          # Specified per ExternalSecret
        config: production          # Specified per ExternalSecret
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: project-b-secrets
  namespace: staging
spec:
  secretStoreRef:
    kind: ClusterSecretStore
    name: doppler-oidc-store
  data:
    - secretKey: API_KEY
      remoteRef:
        key: API_KEY
        project: project-b          # Different project
        config: staging              # Different config
```

**Example: Using with dataFrom.extract**

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: project-c-all-secrets
spec:
  secretStoreRef:
    kind: ClusterSecretStore
    name: doppler-oidc-store
  dataFrom:
    - extract:
        key: "*"                    # Fetch all secrets
        project: project-c          # Specified per ExternalSecret
        config: development         # Specified per ExternalSecret
```

**Example: Using with Personal Token**

```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: doppler-personal-token-store
spec:
  provider:
    doppler:
      auth:
        secretRef:
          dopplerToken:
            name: doppler-personal-token
            namespace: external-secrets
            key: dopplerToken
      # No project/config here - will be specified per ExternalSecret
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: project-a-secrets
spec:
  secretStoreRef:
    kind: ClusterSecretStore
    name: doppler-personal-token-store
  data:
    - secretKey: API_KEY
      remoteRef:
        key: API_KEY
        project: project-a          # Works with Personal Token too!
        config: production
```

> **Note:** Service Tokens are scoped to a single config, so per-ExternalSecret project/config overrides won't work with Service Tokens. The code will attempt to use the override, but the Doppler API will reject requests to different projects/configs than what the Service Token is scoped to.

## Use Cases

The Doppler provider allows for a wide range of use cases:

1. [Fetch](#1-fetch)
2. [Fetch all](#2-fetch-all)
3. [Filter](#3-filter)
4. [JSON secret](#4-json-secret)
5. [Name transformer](#5-name-transformer)
6. [Download](#6-download)

Let's explore each use case using a fictional `auth-api` Doppler project.

## 1. Fetch

To sync one or more individual secrets:

``` yaml
{% include 'doppler-fetch-secret.yaml' %}
```

![Doppler fetch](../pictures/doppler-fetch.png)

## 2. Fetch all

To sync every secret from a config:

``` yaml
{% include 'doppler-fetch-all-secrets.yaml' %}
```

![Doppler fetch all](../pictures/doppler-fetch-all.png)

## 3. Filter

To filter secrets by `path` (path prefix), `name` (regular expression) or a combination of both:

``` yaml
{% include 'doppler-filtered-secrets.yaml' %}
```

![Doppler filter](../pictures/doppler-filter.png)

## 4. JSON secret

To parse a JSON secret to its key-value pairs:

``` yaml
{% include 'doppler-parse-json-secret.yaml' %}
```

![Doppler JSON Secret](../pictures/doppler-json.png)

## 5. Name transformer

Name transformers format keys from Doppler's UPPER_SNAKE_CASE to one of the following alternatives:

- upper-camel
- camel
- lower-snake
- tf-var
- dotnet-env
- lower-kebab

Name transformers require a specifically configured `SecretStore`:

```yaml
{% include 'doppler-name-transformer-secret-store.yaml' %}
```

Then an `ExternalSecret` referencing the `SecretStore`:

```yaml
{% include 'doppler-name-transformer-external-secret.yaml' %}
```

![Doppler name transformer](../pictures/doppler-name-transformer.png)

### 6. Download

A single `DOPPLER_SECRETS_FILE` key is set where the value is the secrets downloaded in one of the following formats:

- json
- dotnet-json
- env
- env-no-quotes
- yaml

Downloading secrets requires a specifically configured `SecretStore`:

```yaml
{% include 'doppler-secrets-download-secret-store.yaml' %}
```

Then an `ExternalSecret` referencing the `SecretStore`:

```yaml
{% include 'doppler-secrets-download-external-secret.yaml' %}
```

![Doppler download](../pictures/doppler-download.png)
