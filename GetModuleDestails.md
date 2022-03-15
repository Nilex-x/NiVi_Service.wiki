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

| Name              | Type                                                                                   | Example                                                                     | Nullable |
|-------------------|----------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|----------|
| Title             | String                                                                                 | `B0 - English - TEPitech`                                                   | No       |
| End_register      | String                                                                                 | `2022-02-05`                                                                | No       |
| Closed            | String                                                                                 | `1 \| 0`                                                                    | No       |
| Opened            | String                                                                                 | `1 \| 0`                                                                    | No       |
| Credits           | Number                                                                                 | `1`                                                                         | No       |
| Description       | String                                                                                 | `What is TEPitech?.....`                                                    | No       |
| Resp              | Array<[Resp](https://github.com/Nilex-x/NiVi_Service/wiki/Types#responsable-type)>     | [link](https://github.com/Nilex-x/NiVi_Service/wiki/Types#responsable-type) | No       |
| Allow_registered  | String                                                                                 | `1 \| 0`                                                                    | Yes      |
| color             | String                                                                                 | `Orange`                                                                    | Yes      |
| Activites         | Array<[Activities](https://github.com/Nilex-x/NiVi_Service/wiki/Types#activites-type)> | [link](https://github.com/Nilex-x/NiVi_Service/wiki/Types#activites-type)   | No       |
| StudentRegistered | Array<[Student](https://github.com/Nilex-x/NiVi_Service/wiki/Types#student-type)>      | [link](https://github.com/Nilex-x/NiVi_Service/wiki/Types#student-type)     | Yes      |
| File              | Array<String>                                                                          | `[".../file/..../.../../", ".../file/../.../.."]`                           | No       |
| Competence        | String                                                                                 | `???`                                                                       | No       |