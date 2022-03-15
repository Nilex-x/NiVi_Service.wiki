# GetModule Query

## Query

```
query GetModules($keyAuth: String!) {
  GetModules(KeyAuth: $keyAuth) {
    semester
    begin
    end
    scolaryear
    code
    status
    codeinstance
    title
    credits
    open
  }
}
```

## Arguments

| Args        | Type        | Example            |
| ----------- | ----------- | -------------------|
| keyAuth     | String      | "auth-XXXXXXXXXXX" |

## Return Value

### Array:
| Name         | Type   | Example                             | Nullable |
|--------------|--------|-------------------------------------|----------|
| Semester     | Number | `0`                                 | Yes      |
| Begin        | String | `2022-02-22`                        | No       |
| End          | String | `2022-03-22`                        | No       |
| Scolaryear   | String | `2021`                              | No       |
| Code         | String | `B-ANG-058`                         | No       |
| Codeinstance | String | `TLS-1-0`                           | No       |
| Status       | String | `ongoing \| notregistered \| valid` | No       |
| Title        | String | `B0 - English`                      | No       |
| Credits      | String | `3`                                 | No       |
| Open         | String | `0 \| 1`                            | No       |
