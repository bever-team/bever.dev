# Language reference

::: warning Pre-alpha
The language is expected to change. Constructs, keywords, and defaults described here may change or be removed in the next release. See [Status](/guide/what-is-bever#status).
:::

This is the complete Bever language, version 0.7. Anything not described here is reported by the compiler as an error; constructs that are planned but not implemented yet are [reserved](#reserved-words) and reported as *not supported yet*. The [roadmap](/roadmap) shows what is planned.

## Files and layout

- Source files end in `.bev`. All files under `bev/` form one model; a file sees the entities it declares and the ones it [imports](#export-and-import).
- Indentation is significant and uses spaces. A declaration starts at the beginning of a line; its members are indented below it.
- `#` starts a comment that runs to the end of the line (except inside a quoted string).
- Names of entities, fields, enum options, pickers, and roles start with an ASCII letter and contain only ASCII letters and digits.

A model consists of these top-level declarations:

```text
Import ... From ...     entities of another file used in this one
[Export] Entity <Name>  a kind of record
Identity                sign-in with accounts (at most one)
Role <Name>             a group of accounts that By rules can name
Action ...              what may be done, and by whom
```

## Field paths

Clauses that refer to a field name it directly: `OrderBy DueDate`, `By Owner`, `Fields Title, Status`. The field belongs to the entity of the surrounding declaration. A leading `/` (`/Title`) is an error.

A path follows relationships to another entity's field, separating the fields with `/`: on an `Expense` with `Field Claim -> Claim`, `Claim/Status` is the status of the expense's claim, and `Claim/Department/Head` goes one step further. Every field but the last must be a relationship to a single entity (not `Identity`). Paths work in `By`, `When` and `Rule` conditions, `OrderBy`, `SearchBy`, and the `Listing`, `Details`, and `Field` labels of `Present`. A path in `Listing` or `Details` must end at a field that is not a relationship. Forms, `Input`, `RecordLabel`, and `Transition` take the entity's own fields.

```bev
Entity Expense
    Field Claim -> Claim
    Field Category -> Category
    Field Amount Money

    Rule Amount <= Category/LimitPerItem "Amount is over the category limit"

    Present
        Listing
            Fields Amount, Category/Name, Claim/Title

Action Read Expense
    By Claim/Employee
    By Claim/Department/Head
    OrderBy Claim/Title

Action Update, Delete Expense
    When Claim/Status = Draft
        By Claim/Employee
```

The server follows a path whatever the caller may read, to decide permissions and rules; nothing it finds that way is shown. When a relationship on the way is empty or its record is deleted, the path's value is empty: a rule passes, a `When` does not hold, and `By` matches no one. A rule is checked when its own record is saved, so lowering `LimitPerItem` does not change expenses already saved. A shown column (`Fields Claim/Title`) appears only to callers who may read every record on the way; to others it is empty. `OrderBy` and `SearchBy` paths still order and match by the related value for everyone who may list the records, so use them only on values those people may know.

## Export and import

```bev
# crm/customers.bev
Export Entity Customer
    Field Name Text(100)

# sales/orders.bev
Import Customer From "../crm/customers.bev"

Entity Order
    Field Customer -> Customer
```

`Export Entity` lets other files import the entity; an entity without `Export` is private to its file. `Import <Name>, ... From "<path>"` names exported entities of another file of the model, by a path relative to the importing file that ends in `.bev`.

A file may use the entities it declares and the ones it imports, as relationship targets and in `Action` declarations. An imported entity brings its named pickers. `Identity` needs no import. Entity names are unique across the whole model even when they are not exported, because they decide HTTP routes and tables.

## Identity

```bev
Identity
    Registration Enabled
```

| Member | Meaning |
| --- | --- |
| `Registration Enabled` | People may create their own accounts. |
| `Summary Label Email` | Accounts are labeled by email. This is the default and the only option. |

Declaring `Identity` enables sign-in, sign-out, and session endpoints, the `-> Identity` relationship target, roles, and `By <Field>` rules. `Identity` is reserved: it cannot be an entity name or an action target.

## Role

```bev
Identity

Role Agent
Role Manager

Action Read Ticket
    By Agent
    By Owner
```

```text
Role <Name>
```

A role names a group of accounts. It requires `Identity`, has no members, and is visible in every file without an import. Role names are unique across the model ignoring case, and cannot be `Anyone`, `Authenticated`, `Administrator`, or `Identity`. Accounts are assigned to roles outside the model: with [`bever identity role`](/reference/cli#bever-identity), or by an Administrator in the app. Levels and inheritance between roles are [planned](/roadmap).

## Entity

```text
[Export] Entity <Name>
    Field <Name> <Type> [= <Default>]
    ...
    [Rule <Condition> "<Message>"
    ...]
    [Present
        ...]
```

An entity has fields, any number of [rules](#rules), and at most one `Present` block. Two entities may not produce the same HTTP route (for example `Box` and `Boxe` both map to `/boxes`).

### Fields

```text
Field <Name> <Type>[?] [= <Default>]
```

`?` makes the field optional. Names are unique within an entity (ignoring case) and may not be a system field: `Id`, `CreatedOn`, `CreatedBy`, `ModifiedOn`, `ModifiedBy`, `DeletedOn`, `DeletedBy`.

### Types

| Type | JSON value | Validation |
| --- | --- | --- |
| `Text` | string | Required text must not be blank |
| `Text(n)` | string | At most `n` characters (`n` ≥ 1) |
| `Boolean` | `true` / `false` | |
| `Int` | number | 32-bit integer |
| `Decimal` | number | Exact decimal |
| `Money` | number | Exact decimal |
| `Date` | `"YYYY-MM-DD"` | |
| `DateTime` | `"YYYY-MM-DDTHH:MM[:SS[.fff]]Z"` or with `±HH:MM` | Stored as UTC |
| `Time` | `"HH:MM"` or `"HH:MM:SS"` | |
| `Email` | string | `name@domain.tld`, at most 254 characters |
| `Phone` | string | `+`, digits, spaces, `( ) - .`; at least 3 digits; at most 32 characters |
| `Url` | string | Absolute `http` or `https` URL |
| `Enum(A, B, ...)` | `"A"` | One of the option names |
| `State(A, B, ...)` | `"A"` | One of the states; changed only by [transitions](#transitions) |
| `-> Entity` | `"<id>"` | A record the caller may pick |
| `-> Identity` | `"<id>"` | A live account (requires `Identity`) |

### Enums

```text
Enum(<Option>[ = <Integer>], ...)
```

Options are unique names. An option may have an integer value; the API then also accepts the integer on input, and always stores and returns the name.

### States

```bev
Entity Claim
    Field Status State(Draft, Submitted, Approved, Rejected) = Draft
```

```text
State(<State>, ...) = <Initial>
```

A state field holds where a record is in its lifecycle. Every new record starts in the default state, which is required. Create and update requests cannot set the field; it changes only through the [transitions](#transitions) declared for it. States are plain names, and words that conditions use (`Null`, `Today`, `Now`, `True`, `False`, `And`, `Or`, `Not`, `In`) cannot be state names; a state field cannot be optional (`?`) and its states have no integer values. Otherwise a state field behaves like an enum: in rules, `OrderBy` (declaration order), `SearchBy`, and `RecordLabel`. Changing a required field between `Enum` and `State` with the same options keeps its stored data; an optional enum becomes required, which needs a backfill.

### Relationships

```text
Field <Name> -> <Entity>[?] [OnDelete Restrict|Cascade|SetNull] [Pick <Picker>]
```

| Clause | Meaning |
| --- | --- |
| `OnDelete Restrict` | Default. Deleting the target is refused while references exist. |
| `OnDelete Cascade` | Deleting the target deletes the referencing records. |
| `OnDelete SetNull` | Deleting the target clears the reference. Requires `?`. |
| `Pick <Picker>` | Pick targets with the named picker `Action Pick <Entity> As <Picker>`. |

The clauses may appear in either order, each at most once. An entity that is the target of a relationship needs a field that can label its records (see `RecordLabel`).

### Defaults

| Field type | Default syntax |
| --- | --- |
| `Boolean` | `True` or `False` |
| `Int` | a whole number, e.g. `= 1` |
| `Decimal`, `Money` | a number, e.g. `= 9.95` |
| `Enum(...)` | an option name, e.g. `= Open` |
| `State(...)` | a state name, e.g. `= Draft` (required) |
| `Text`, `Email`, `Phone`, `Url`, `Date`, `DateTime`, `Time` | a quoted value in the type's format, e.g. `= "NL"`, `= "09:00"` |

Relationships have no defaults. A default applies when a create request leaves the field out.

### Rules

```bev
Entity Refund
    Field Amount Money
    Field Status Enum(Draft, Approved, Rejected) = Draft
    Field Reason Text(500)?
    Field Minimum Int?
    Field Maximum Int?
    Field DueDate Date?

    Rule Amount > 0 "Amount must be positive"
    Rule Status In (Draft, Approved) Or Reason != Null "Give a reason for a rejection"
    Rule Minimum <= Maximum "Minimum cannot exceed maximum"
    Rule Not (DueDate < Today) "Due date cannot be in the past"
```

```text
Rule <Condition> "<Message>"
```

A rule is checked on every create and update, against the record as it will be after the change. When the condition is false, the change is refused with the message as a validation error on the first field the rule names.

| Condition | Meaning |
| --- | --- |
| `<Field> = <Value>` | Comparison; also `!=`, `<`, `<=`, `>`, `>=`. The field may stand on either side. |
| `<Field> = <Field>` | Comparison of two fields of the same type |
| `<Field> In (<Value>, ...)` | The field equals one of the values |
| `<Field> = Null`, `<Field> != Null` | The field is empty, or not |
| `<Condition> And <Condition>` | Both hold |
| `<Condition> Or <Condition>` | Either holds |
| `Not <Condition>` | The condition does not hold |
| `( <Condition> )` | Grouping. `Not` binds tightest, then `And`, then `Or`. |

Values are written as in [defaults](#defaults): numbers, `True` or `False`, enum option names, and quoted values for text, dates, and times. `Today` is the current date (for `Date` fields) and `Now` the current date and time (for `DateTime` fields), both in UTC. An enum option name means the option even when a field has the same name.

| Field type | Comparisons |
| --- | --- |
| `Int`, `Decimal`, `Money` | all; these types compare with each other |
| `Date`, `DateTime`, `Time` | all |
| `Text`, `Email`, `Phone`, `Url` | `=`, `!=`, `In`; exact and case-sensitive |
| `Boolean`, `Enum(...)`, `State(...)` | `=`, `!=`, `In` |
| `-> Entity`, `-> Identity` | `= Null` and `!= Null` only |

An empty field makes a comparison unknown, and a rule fails only when its condition is false, as with SQL `CHECK` constraints. `Amount > 0` therefore passes when `Amount` is empty; write `Amount != Null And Amount > 0` to require a value as well. Rules are enforced by the server only, not by the database, and apply to records as they are saved: existing records that break a new rule are not changed until someone updates them.

## Action

```text
Action <Verbs> <Entity> [As <Picker>]
    By <Subject>
    [By <Subject> ...]
    [When <Condition>
        By <Subject>
        [By <Subject> ...]]
    [OrderBy <Field> [Asc|Desc]]
    [SearchBy <Field>, ...]

Action <Name> <Entity>
    Transition <StateField> <From>, ... -> <To>
    By <Subject>
    [By <Subject> ...]
    [When <Condition>
        By <Subject> ...]
```

An action needs at least one `By`, directly or under a `When`.

### Verbs

`Create`, `Read`, `Update`, `Delete`, `Pick`, and `Crud` (the first four). Separate several with commas: `Action Create, Read Order`. Each verb may be declared once per entity, except `Pick`: one default picker plus any number of named ones (`Action Pick Project As Managed`). `As` is valid only on `Pick`.

### Transitions

```bev
Identity
Role Finance

Entity Claim
    Field Title Text(200)
    Field Employee -> Identity
    Field Status State(Draft, Submitted, Approved, Rejected) = Draft

Action Submit Claim
    Transition Status Draft, Rejected -> Submitted
    By Employee

Action Approve Claim
    Transition Status Submitted -> Approved
    By Finance

Action Reject Claim
    Transition Status Submitted -> Rejected
    By Finance
```

A transition is a named action that moves a [state field](#states) of its entity from one of the listed states to another. Its name is a business verb such as `Submit` or `Approve`, unique per entity ignoring case, and not one of the CRUD verbs; it becomes the route `POST /claims/{id}/submit`. The `By` rules decide who may run it, checked against the record as stored, as for `Update`; `OrderBy` and `SearchBy` do not apply. An action has exactly one `Transition`, which lists each state it leaves once and never enters a state it leaves.

A transition on a record that is not in one of its From states is refused. Entity [rules](#rules) are checked against the record in its new state, so `Rule Status = Draft Or Title != "Untitled" "Name the claim before submitting it"` blocks submitting an unnamed claim. Transitions take no input yet.

### By

| Subject | Allows |
| --- | --- |
| `Anyone` | everyone |
| `Authenticated` | any signed-in account |
| `<Role>` | any account assigned the [role](#role) |
| `<Field>` | the account in the field, which must be a `-> Identity` field of this entity |

`Anyone` and `Authenticated` always name the subjects, never fields. A name that is both a role and a field of the entity is an error; rename one. Every action needs at least one `By`; any matching rule allows the request. On `Read` and `Pick`, role rules allow every record, and field rules filter lists and lookups to the matching records. Administrators and grants (managed with `bever identity`) allow in addition to the rules.

### When

```bev
Action Update, Delete Claim
    When Status In (Draft, Rejected)
        By Employee
    By Finance

Action Read Claim
    By Employee
    When Status != Draft
        By Finance
```

The `By` rules indented under `When <condition>` allow only while the condition holds for the record as it is stored, before the change. Here the employee edits a claim only while it is a draft or rejected, Finance at any time; Finance sees a claim only once it has left Draft. An action may have several `When` blocks and plain `By` lines side by side, and any rule that matches allows the request. Only `By` lines go under a `When`.

The condition is written like a [rule](#rules) condition, over the entity's fields, with `Today` and `Now`. Unlike a rule, a comparison with an empty field never satisfies it: `When Amount > 1000` does not hold when `Amount` is empty, so a missing value never grants access. `= Null` and `!= Null` still test whether a field is empty, so `When Amount = Null` holds for an empty amount. On `Read` and `Pick`, conditions filter lists and lookups to the records they hold for. `When` is not valid on `Create`, because a new record has nothing stored to check; conditions on new records are entity rules. Transitions take `When` like any other action.

### OrderBy

Valid where the declaration includes `Read`. Sorts lists by a non-relationship field (enums and states in declaration order), or by `CreatedOn` or `ModifiedOn`. `Asc` is the default. Without `OrderBy`, lists show the newest records first.

### SearchBy

Valid where the declaration includes `Read` or `Pick`. Lists the fields that relationship pickers search, which must be `Text`, `Email`, `Phone`, `Url`, enum, or state fields. `SearchBy` on `Read` is unused, and an error, when the entity declares a default `Pick`. Without `SearchBy`, pickers search the record label when it is text.

## Present

```text
Present
    Label "<text>"
    PluralLabel "<text>"
    RecordLabel <Field>
    Field <Field>
        Label "<text>"
    Listing
        Fields <Field>, ...
    Details
        Fields <Field>, ...
    Creating
        Mode Page|Modal|None
        Fields <Field>, ...
        Input <Field>
            Picker Dropdown|Combobox|Modal
    Editing
        Mode Page|Modal|Inline|None
        Fields <Field>, ...
        Input <Field>
            Picker Dropdown|Combobox|Modal
    Actions
        <Create|Read|Update|Delete|TransitionName>
            Label "<text>"
            Emphasis Default|Primary|Destructive
            Confirm "<text>"
            Place <Placement>, ...
            Order <integer>
            Hidden true|false
```

Every member is optional and may appear at most once. Field paths are fields of the same entity (`Title`). `RecordLabel` must be a `Text`, `Email`, `Phone`, `Url`, `Int`, `Decimal`, `Date`, `DateTime`, `Boolean`, enum, or state field. `Listing`, `Details`, and `Field` labels may name [paths](#field-paths) such as `Claim/Title`. `Input` applies to single-target relationships in the experience's fields. `Creating` and `Editing` fields cannot include state fields, and default forms leave them out. A non-`None` `Creating` mode requires a `Create` action; a non-`None` `Editing` mode requires `Update`.

Placements by action:

| Action | Allowed places | Default |
| --- | --- | --- |
| `Create` | `ListingToolbar` | `ListingToolbar` |
| `Read` | `Navigation`, `ListingRow`, `DetailsToolbar` | `Navigation`, `ListingRow` |
| `Update` | `ListingRow`, `DetailsToolbar` | both |
| `Delete` | `ListingRow`, `DetailsToolbar` | both |
| a transition | `ListingRow`, `DetailsToolbar` | both |

`Present` is presentation only: it adds, removes, or changes no API route or permission. See the [Presentation guide](/guide/presentation) for the defaults.

## Reserved words

These planned constructs are reserved and currently produce *not supported yet*: `Computed`, `Aggregate`, `Rule` under `Action`, `Approval`, `On`, `Schedule`, `Notify`, `Query`, `Audit`, `Seed`, and the types `Duration`, `File`, `Image`, and `Multiple`. Relationships to several entities (`-> A Or B`) and members of a `Role` (`Levels`, `Inherits`) are reserved the same way. `By ... Where ...` is an error that points to [`When`](#when).
