# GetModuleDetails

## Query

```
query GetModuleDetail($keyAuth: String!, $scolaryear: String!, $codemodule: String!, $codeinstance: String!) {
  GetModuleDetail(KeyAuth: $keyAuth, scolaryear: $scolaryear, codemodule: $codemodule, codeinstance: $codeinstance) {
    title
    end_register
    closed
    opened
    credits
    description
    competence
    resp {
      title
      picture
    }
    allow_register
    color
    activites {
      codeacti
      module_title
      title
      description
      type_title
      deadline
      end_register
      end
      register
      id_projet
      project_title
    }
    studentRegistered {
      promo
      picture
      name
      login
    }
    file
  }
}
```

## Arguments

| Args         | Type        | Example            |
| ------------ | ----------- | -------------------|
| keyAuth      | String      | "auth-XXXXXXXXXXX" |
| scolaryear   | String      | "2021"             |
| codemodule   | String      | "B-CCP-400"        |
| codeinstance | String      | "TLS-4-1"          |

## Return Value

