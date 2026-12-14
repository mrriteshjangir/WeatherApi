# Provider configuration

Configure REACT_APP_RAPIDAPI_KEY and REACT_APP_WEATHER_API_KEY in the deployment process environment. Do not commit active provider keys or passwords. Create React App reads REACT_APP_ variables at build time, including from local .env files. Rebuild after changing them.

Rotate previously committed credentials with their providers and update all consumers before revoking old keys. Provider account permissions and delivery/response behavior still require staging verification using replacement credentials.

Create React App embeds REACT_APP_ values into the browser bundle at build time. These values are visible to visitors. Use provider restrictions for public identifiers; put privileged credentials behind a separately authenticated backend proxy. This change removes hardcoded Git literals and does not make browser-bundled credentials secret.
