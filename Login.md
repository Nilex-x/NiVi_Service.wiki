# Login Query

## Query

```
query Login($keyAuth: String!) {
  Login(KeyAuth: $keyAuth) {
    login
    lastname
    firstname
  }
}
```
## Arguments

| Args        | Type        | Example            |
| ----------- | ----------- | -------------------|
| keyAuth     | String      | "auth-XXXXXXXXXXX" |

## Return Values

| Name      | Type   | Example              | Nullable |
|-----------|--------|----------------------|----------|
| Login     | String | `XXX.XXX@epitech.eu` | No       |
| Lastname  | String | "Moreau"             | No       |
| Firstname | String | "Nicolas"            | No       |