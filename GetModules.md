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