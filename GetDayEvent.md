# GetDayEvent Query

## Query

```
query GetDayEvent($keyAuth: String!, $end: String!, $start: String!) {
  GetDayEvent(KeyAuth: $keyAuth, end: $end, start: $start) {
    scolaryear
    codemodule
    codeinstance
    codeevent
    codeacti
    semester
    titlemodule
    acti_title
    end
    start
    total_students_registered
    title
    type_code
    is_rdv
    type_title
    nb_hours
    allowed_planning_start
    allowed_planning_end
    nb_group
    nb_max_students_projet
    salle
    nb_seat
    module_available
    module_registered
    past
    allow_register
    event_registered
    project
  }
}
```

## Arguments

| Args        | Type        | Example            |
| ----------- | ----------- | -------------------|
| keyAuth     | String      | "auth-XXXXXXXXXXX" |
| end         | String      | "2021-02-15"       |
| start       | String      | "2021-02-16"       |