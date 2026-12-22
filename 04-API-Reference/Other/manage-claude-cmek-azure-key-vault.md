---
title: "Set up CMEK with Azure Key Vault - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/cmek-azure-key-vault"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:52Z"
tags: ["api"]
---

2.  [Encryption keys (CMEK)](manage-claude-cmek.md)

# Set up CMEK with Azure Key Vault

Create an Azure Key Vault key, give Anthropic access to it, and put it to use in Claude Platform or Claude Enterprise.

/claude-api help me configure a customer-managed encryption key with Azure Key Vault

claude.ai/codeWeb



## Before you start

In Claude:

- Customer-managed encryption keys (CMEK) are [turned on for your organization](manage-claude-cmek.md#availability).
- The Compliance API is on, and Anthropic has [approved your organization for Access Transparency](manage-claude-access-transparency.md#access-transparency-with-customer-managed-keys).
- You have your Anthropic organization ID, the UUID without the `org_` prefix. Copy it from [Organization](spending-rate-limits.md) in the Claude Console or from the **Organization and access** page under **Organization settings** in claude.ai. Whoever creates the key needs it.
- You’re an Organization Admin on Claude Platform, or an Owner or Primary Owner on Claude Enterprise.
- On Claude Platform, you have a workspace that [retains data](manage-claude-cmek-data-retention.md#data-retention), ideally a new one, because [existing data stays under Anthropic’s key](manage-claude-cmek-how-it-works.md#when-your-key-takes-effect).
- On Claude Enterprise, you know [which features turn off or change](manage-claude-cmek-coverage-claude-enterprise.md#turned-off-or-changed).

In Azure:

- You can create keys in your key vault and assign RBAC roles on it.
- You can create service principals in your Entra tenant (Application Administrator, Cloud Application Administrator, or an equivalent custom role).
- The vault has a diagnostic setting for the `AuditEvent` log category. Without one, Anthropic’s key operations leave no audit trail.

## In Azure: create the key

After a failed **Verify** or **Add**, see the [fixes for Azure Key Vault](manage-claude-cmek-troubleshooting.md#azure-key-vault).

These steps give Anthropic’s multitenant application access to your key:

- **Name:** `anthropic-cmek-client-us`
- **Client ID:** `8635ae1a-3e5d-44e8-a4ed-e0f614466f87`

Use only this client ID and name, never ones sent by email or chat. The application requests no Microsoft Graph permissions. The role you assign lets it read your key’s metadata and use the key to wrap and unwrap other keys.

### Check the vault

For the lowest latency, use a vault in `northcentralus` or `eastus2`. Run this first, in the Azure CLI or Cloud Shell:

```python
az keyvault show --name <your-vault-name> \
  --query "{sku:properties.sku.name, rbac:properties.enableRbacAuthorization, purge:properties.enablePurgeProtection, pub:properties.publicNetworkAccess, net:properties.networkAcls.defaultAction, ipRules:properties.networkAcls.ipRules, uri:properties.vaultUri, tenantId:properties.tenantId}"
```



| Field | Must be |
|:---|:---|
| `sku` | `"premium"` for an [AES key](#choose-a-key-type). `"standard"` supports only software-protected RSA keys. |
| `rbac` | `true` |
| `purge` | `true`. If it’s `false` or `null`, turn on purge protection first. You can’t turn it off again. |
| `pub` | `"Enabled"`. Private endpoints aren’t supported. |
| `net` | `"Allow"`, or `"Deny"` with [Anthropic’s outbound IP addresses](../Endpoints/ip-addresses.md#outbound-ip-addresses) in `ipRules` |

Copy `uri` (the vault URI) and `tenantId`.

### Choose a key type

For every new key, Anthropic strongly recommends 256-bit AES. An AES key requires a Premium vault. RSA keys are also supported.

| Key type | `--kty` value | Size | Vault `sku` |
|:---|:---|:---|:---|
| AES, hardware-protected (strongly recommended) | `oct-HSM` | 256-bit | Premium |
| RSA, hardware-protected | `RSA-HSM` | 3072-bit or larger | Premium |
| RSA, software-protected | `RSA` | 3072-bit or larger | Standard or Premium |

If you already use an RSA key for CMEK, don’t add an AES version to it. Moving an existing key to AES isn’t currently supported.

### Create the key and grant access

On this page, `<ORGANIZATION_UUID>` is your [Anthropic organization ID](#prerequisites) in lowercase. To use a key you already have, [add the organization tag](#organization-tag) first. If the vault’s `net` is `"Deny"`, run this page’s `az keyvault key` commands from an address the vault allows.

Azure portalAzure portal

Azure CLIAzure CLI

Azure portal

1.  1

    ### Create Anthropic’s service principal

    Open Cloud Shell from the portal’s top navigation bar. Run this command:

    ``` shiki
    az ad sp create --id 8635ae1a-3e5d-44e8-a4ed-e0f614466f87
    ```

    

    If the service principal already exists, continue to the next step.

2.  2

    ### Confirm the service principal exists

    Go to **Microsoft Entra ID \> Enterprise applications** and clear the default application-type filter. Search for `anthropic-cmek-client-us`.

3.  3

    ### Create the key in your vault

    In Cloud Shell, switch to Bash and run this command. It creates an AES key, limits it to wrapping and unwrapping, and adds the organization tag.

    ``` shiki
    az keyvault key create \
      --vault-name <your-vault-name> \
      --name <your-key-name> \
      --kty oct-HSM --size 256 \
      --ops wrapKey unwrapKey \
      --tags anthropic-org-<ORGANIZATION_UUID>=true
    ```

    

    Replace the placeholders:

    - **`<your-vault-name>`:** the name of your key vault
    - **`<your-key-name>`:** a name that no other key in the vault uses (reusing a name adds a new version to the existing key)
    - **`<ORGANIZATION_UUID>`:** your Anthropic organization ID in lowercase

    To create an RSA key instead, replace `--kty oct-HSM --size 256` with `--kty RSA-HSM --size 3072` in a Premium vault or `--kty RSA --size 3072` in any vault.

4.  4

    ### Open the key’s access control

    Open your key vault and select **Keys**. Open the key itself, not the vault. Select its **Access control (IAM)** tab and click **Add \> Add role assignment**.

5.  5

    ### Select the role

    On the **Role** tab, select **Key Vault Crypto Service Encryption User**. Click **Next**.

6.  6

    ### Add Anthropic’s service principal

    On the **Members** tab, click **Select members**. Search for `anthropic-cmek-client-us` and select it. Click **Select**, then click **Next**.

7.  7

    ### Review and assign

    On the **Review + assign** tab, click **Review + assign**.

Azure CLI

1.  1

    ### Create Anthropic’s service principal

    ``` shiki
    az ad sp create --id 8635ae1a-3e5d-44e8-a4ed-e0f614466f87
    ```

    

    Copy the `id` field from the output.

    If the command exits with an “already exists” error, get the `id` with this command instead:

    ``` shiki
    az ad sp show --id 8635ae1a-3e5d-44e8-a4ed-e0f614466f87 --query id -o tsv
    ```

    

2.  2

    ### Create the key in your vault

    This command creates an AES key, limits it to wrapping and unwrapping, and adds the organization tag.

    ``` shiki
    az keyvault key create \
      --vault-name <your-vault-name> \
      --name <your-key-name> \
      --kty oct-HSM --size 256 \
      --ops wrapKey unwrapKey \
      --tags anthropic-org-<ORGANIZATION_UUID>=true
    ```

    

    Replace the placeholders:

    - **`<your-vault-name>`:** the name of your key vault
    - **`<your-key-name>`:** a name that no other key in the vault uses (reusing a name adds a new version to the existing key)
    - **`<ORGANIZATION_UUID>`:** your Anthropic organization ID in lowercase

    To create an RSA key instead, replace `--kty oct-HSM --size 256` with `--kty RSA-HSM --size 3072` in a Premium vault or `--kty RSA --size 3072` in any vault.

3.  3

    ### Grant the Anthropic service principal access to your key

    ``` shiki
    VAULT_ID=$(az keyvault show --name <your-vault-name> --query id -o tsv)

    az role assignment create \
      --role "Key Vault Crypto Service Encryption User" \
      --assignee-object-id <sp-object-id> \
      --assignee-principal-type ServicePrincipal \
      --scope "${VAULT_ID}/keys/<your-key-name>"
    ```

    

    Replace the placeholders:

    - **`<your-vault-name>`:** the name of your key vault
    - **`<sp-object-id>`:** the `id` value from the first step
    - **`<your-key-name>`:** the name of the key

Whoever adds the key in Claude needs the vault URI, the key name, and the tenant ID.

### Add the organization tag to a key you already have

Verification fails without the organization tag. The key must be one of the [supported types](#choose-a-key-type).

Instead of creating a key, run this command in the Azure CLI or Cloud Shell. It limits the key to `wrapKey` and `unwrapKey`. It also replaces the current version’s tags, so list any you want to keep in `--tags` as `name=value`.

```python
az keyvault key set-attributes \
  --vault-name <your-vault-name> \
  --name <your-key-name> \
  --ops wrapKey unwrapKey \
  --tags anthropic-org-<ORGANIZATION_UUID>=true
```



You still need the service principal and role assignment steps.

## In Claude: add and attach the key

To script this part on Claude Platform, [use the Admin API](manage-claude-cmek-admin-api.md) instead.

Claude PlatformClaude Platform

Claude EnterpriseClaude Enterprise

Claude Platform

1.  1

    ### Open the encryption key settings

    In the Claude Console, open [Encryption keys](platform-claude-com-playground.md#encryption-keys) on the Data retention page. If the section isn’t there, select **Organization** from the dropdown menu at the top.

2.  2

    ### Add the key

    Under **Encryption keys**, click **Add key**. Enter a **Display name**, select **Azure Key Vault**, and click **Continue**.

3.  3

    ### Enter the key details

    Check that your key has the **Organization tag** shown in the dialog box. Enter the **Vault URI**, **Key name**, and **Tenant ID**, leave **Client ID** empty, and click **Add**.

4.  4

    ### Verify the key

    In the **Encryption keys** list, click **Verify** next to the key. **Connected** appears when the check passes. If **Connection failed** appears instead, see [Troubleshoot CMEK](manage-claude-cmek-troubleshooting.md).

5.  5

    ### Attach the key to a workspace

    
    Attaching a key [can’t be undone](manage-claude-cmek-key-lifecycle.md#what-each-action-does). You can’t remove it from the workspace or replace it. If the key is deleted, Anthropic can’t recover the data it protects.

    1.  At the top of the Data retention page, select the workspace from the dropdown menu.
    2.  Under **Encryption key**, select the key and click **Save**.
    3.  Select the checkbox to confirm that you have read the CMEK documentation, then click **Confirm**.

    You see **Workspace settings updated.** Once the key [takes effect](manage-claude-cmek-how-it-works.md#when-your-key-takes-effect), your cloud provider’s audit log shows Anthropic’s calls to the key.

    In an organization with [legacy zero data retention (Legacy ZDR)](manage-claude-cmek-data-retention.md#zdr-organizations), after you select the workspace, select **Standard data retention** so that **Encryption key** appears. After you click **Save**, click **Accept** on the data retention terms.

Claude Enterprise

On Claude Enterprise, CMEK applies to the whole organization, and you can add only one key.



Adding a key [can’t be undone](manage-claude-cmek-key-lifecycle.md#what-each-action-does). You can’t remove it from the organization or replace it. If the key is deleted, Anthropic can’t recover the data it protects.

Adding the key [turns off or changes some features](manage-claude-cmek-coverage-claude-enterprise.md#turned-off-or-changed) for every user. To try CMEK first, use a separate organization.

1.  1

    ### Open the encryption key settings

    Open the [Data and privacy](https://claude.ai/admin-settings/data-privacy-controls) page under **Organization settings** in claude.ai and find **Encryption keys**.

2.  2

    ### Add the key

    Click **Add key**. Enter a **Display name** and select **Azure Key Vault**. Select the checkbox to confirm that you have read the CMEK documentation, then click **Continue**.

3.  3

    ### Enter the key details

    Check that your key has the **Organization tag** shown in the dialog box. Enter the **Vault URI**, **Key name**, and **Tenant ID**, leave **Client ID** empty, and click **Add**.

4.  4

    ### Confirm that the key was added

    The check can take up to 30 seconds. When **Encryption key configured.** appears, click **Done**. If **The encryption key couldn’t be added.** appears instead, [find the cause and retry](manage-claude-cmek-troubleshooting.md#claude-ai-add-fails).

    Your key protects data written from then on. Tell your users [which features changed](manage-claude-cmek-coverage-claude-enterprise.md#turned-off-or-changed).

[PreviousGoogle Cloud KMS](manage-claude-cmek-google-cloud-kms.md)[NextSet up CMEK on Claude Platform on AWS](manage-claude-cmek-claude-platform-on-aws.md)
