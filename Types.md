# Welcome to page about all type ISS back-end


## UserAll Type
```
type UserAll {
    login: String!,
    lastname: String!,
    firstname: String!,
    picture: String,
    semester: Int,
    promo: Int,
    studentyear: String,!
    credits: Int!,
    gpa: String!,
    scolaryear: String!,
    location: String!,
    course: String!
}
```

## User Type
```
type User {
    login: String!,
    lastname: String!,
    firstname: String!
}
```

## Module Type
```
type Module {
    title_module: String!
    code_module: String!
    scolaryear: String!
    codeinstance: String!
    type_acti: String!
    title_acti: String!
    code_acti: String!
    begin_mod: String!
    end_mod: String!
    registered: Boolean!
}
```

## Student Type
```
type Student {
    login: String
    name: String
    picture: String
    promo: Int
}
```

## Responsable Type
```
type Resp {
    title: String!,
    picture: String!
}
```

## Activites Type
```
type activites {
    codeacti: String
    module_title: String
    title: String
    description: String
    type_title: String
    end_register: String
    deadline: String
    end: String
    register: String
    id_projet: String
    project_title: String
}
```

## ModuleDetails
```
type moduleDetail {
    title: String!
    end_register: String!
    closed: String!
    opened: String!
    credits: Int!
    description: String!
    competence: String!
    resp: [Resp!]!
    allow_register: String
    color: String
    activites: [activites!]!
    studentRegistered: [Student]!
    file: [String!]!
}
```

## Projects Type
```
type Projects {
    title: String!
    code_acti: String!
    code_module: String!
    scolaryear: String!
    codeinstance: String!
    timeline_start: String!
    timeline_end: String!
    timeline_barre: Float!
}
```

## Notes Type
```
type Notes {
    title: String!
    code_acti: String!
    code_module: String!
    scolaryear: String!
    codeinstance: String!
    note: String!
    noteur: String!
}
```

## ActivitesBoard Type
```
type ActivitesBoard {
    title: String!
    code_acti: String!
    code_module: String!
    scolaryear: String!
    codeinstance: String!
    module: String!
    timeline_start: String!
    timeline_end: String!
    timeline_barre: Float!
    salle: String
    registerLink: String!
}
```

## UserHistory Type
```
type UserHistory {
    picture: String
    title: String!
}
```

## History Type
```
type History {
    title: String!
    user: UserHistory!
    content: String!
    date: String!
}
```

## Board Type
```
type Board {
    projets: [Projects!]
    notes: [Notes!]
    activites: [ActivitesBoard!]
    historys: [History!]
}
```

## Planning Type
```
type Planning {
    scolaryear: String!
    codemodule: String!
    codeinstance: String!
    codeacti: String!
    codeevent: String
    semester: Int
    titlemodule: String
    acti_title: String
    start: String
    end: String
    total_students_registered: Int
    title: String
    type_title: String
    type_code: String
    is_rdv: String
    nb_hours: String
    allowed_planning_start: String
    allowed_planning_end: String
    nb_group: Int
    nb_max_students_projet: Int
    salle: String
    nb_seat: String
    module_available: Boolean,
    module_registered: Boolean,
    past: Boolean,
    allow_register: Boolean,
    event_registered: Boolean,
    project: Boolean,
}
```

## EventType Type
```
type EventType {
    code: String,
    seats: String,
    title:  String,
    description: String,
    nb_inscrits: String,
    begin: String,
    end: String,
    location: String,
    user_status: String,
    registed: Boolean!,
    resp: [Resp!]
}
```


## ActiType Type
```
type ActiType {
    module_title: String!,
    title: String!,
    description: String,
    type_title: String,
    type_code: String,
    begin: String,
    start: String,
    end_register: String,
    deadline: String,
    end: String,
    nb_hours: String,
    nb_group: Int,
    num: Int
    register:  Boolean,
    is_projet: Boolean,
    is_note: Boolean,
    nb_notes: String,
    rdv_status: String,
    archive: String,
    nb_planified: Int,
    events: [EventType!]
}
```

## Project Type
```
type Project {
    scolaryear: String!
    codemodule: String!
    codeinstance: String!
    codeacti: String!
    begin: String,
    start: String,
    end: String,
    register: Boolean,
    title: String!,
    description: String,
    registered: [Student!]
}
```

## Modules Type
```
type Modules {
    semester: Int
    begin: String!
    end: String!
    scolaryear: String!
    code: String!
    codeinstance: String!
    status: String!
    title: String!
    credits: String!
    open: String!
}
```