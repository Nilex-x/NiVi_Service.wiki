# GetModuleDetails

## Query

```
query GetAllModule($keyAuth: String!, $scolaryear: String!, $codemodule: String!, $codeinstance: String!) {
  GetModuleDetail(KeyAuth: $keyAuth, scolaryear: $scolaryear, codemodule: $codemodule, codeinstance: $codeinstance) {
    title
    end_register
    closed
    description
    competence
    credits
    opened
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
      end_register
      deadline
      end
      register
      project_title
      id_projet
    }
    studentRegistered {
      login
      name
      picture
      promo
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