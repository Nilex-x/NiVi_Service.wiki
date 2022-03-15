# Query GetUserInfo

## Query

```
query GetUserInfo($keyAuth: String!) {
  GetUserInfo(KeyAuth: $keyAuth) {
    login
    lastname
    firstname
    picture
    semester
    promo
    studentyear
    credits
    gpa
    scolaryear
    location
    course
  }
}
```
## Arguments

| Args        | Type        | Example            |
| ----------- | ----------- | -------------------|
| keyAuth     | String      | "auth-XXXXXXXXXXX" |
