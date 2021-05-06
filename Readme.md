for azure deployment:
1. add configuration in azure app service Application settings: 

clientId

[REDACTED-kv_secret]


2. add Startup Command in general settings:

npm run serve:ssr
