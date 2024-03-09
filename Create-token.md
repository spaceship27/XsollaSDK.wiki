Issue `#2`

```gdscript
$XsollaSDK.create_token(merchant_id, user_id, project_id, email)
```

**Parameters**

- `merchant_id` `*` Merchant ID

- `user_id` `*` User ID

- `project_id` `*` You can find this parameter in your Publisher Account next to the name of the project

- `email` `*` User email

  - Must be valid according to the RFC 822 protocol

`api_key` `*` You need to initialize this variable with a value once per scene in a safe file directory

> [!Caution]
> Please use temporary API keys to reduce the risk of unwanted data access

`*` Required