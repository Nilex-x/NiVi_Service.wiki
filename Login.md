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