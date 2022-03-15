# GetUserInfo Query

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
| keyAuth     | String      | `auth-XXXXXXXXXXX` |

## Return Value

| Name        | Type   | Example                                                 | Nullable |
|-------------|--------|---------------------------------------------------------|----------|
| Login       | String | `XXX.XXX@epitech.eu`                                    | No       |
| Lastname    | String | `Moreau`                                                | No       |
| Firstname   | String | `Nicolas`                                               | No       |
| Picture     | String | `.../file/userprofil/profilview/XXX.XXX@epitech.eu.jpg` | Yes      |
| Semester    | Number | `1`                                                     | Yes      |
| Promo       | Number | `2025`                                                  | Yes      |
| StudentYear | String | `2`                                                     | No       |
| Credits     | Number | `89`                                                    | No       |
| Gpa         | String | `2.31`                                                  | No       |
| Scolaryear  | String | `2021`                                                  | No       |
| Location    | String | `FR/TLS`                                                | No       |
| Course      | String | `bachelor/classic`                                      | No       |
