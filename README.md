# Directus API - Bruno Collection

A comprehensive [Bruno](https://www.usebruno.com/) API collection for [Directus](https://directus.io/) headless CMS.

## Included Endpoints

-   **Authentication** - Login, Logout, Refresh Token, OAuth, Password Reset
-   **Users** - CRUD operations, Invites, Registration, TFA, Email Verification
-   **Items** - CRUD operations, Singletons, Bulk operations
-   **Files** - Upload, Import, CRUD operations
-   **Collections** - Schema management
-   **Fields** - Field definitions
-   **Relations** - Relationship management
-   **Roles & Permissions** - Access control
-   **Policies** - Policy management
-   **Activity & Revisions** - Audit logs
-   **Settings** - Global settings
-   **Assets** - Asset retrieval
-   **Folders** - File organization
-   **Flows & Operations** - Automation workflows
-   **Presets** - Saved configurations

## Installation

1. Download and install [Bruno](https://www.usebruno.com/downloads)
2. Clone or download this repository:
    ```bash
    git clone https://github.com/jacob-404/directus-api-bruno
    ```
3. Open Bruno and click **Open Collection**
4. Navigate to the cloned folder and select it

## Configuration

1. Open the **Local** environment in Bruno (`environments/Local.bru`)
2. Update the `baseUrl` variable to your Directus instance URL:
    ```
    baseUrl: https://your-directus-instance.com
    ```
3. Use the **Authentication > Login** request to obtain an access token
4. Store the `access_token` in your environment secrets

## Usage

1. Select the **Local** environment from the environment dropdown
2. Start with **Authentication > Login** to get your access token
3. Copy the `access_token` from the response and set it as a secret variable
4. All other requests will automatically use the token via Bearer authentication

## License

MIT
