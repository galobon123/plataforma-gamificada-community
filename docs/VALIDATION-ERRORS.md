# Validation errors: how a failed constraint becomes `errors[]`

When request validation fails, the service answers with an RFC 7807 problem document whose
`errors[]` array has one entry per failed field. The mapping lives in
`shared/exceptions/FieldErrors` and is pinned by `FieldErrorsTest`.

## Entry shape

```json
{ "field": "tag", "code": "VALIDATION_TOO_LONG", "params": { "max": 5 }, "message": "size must be between 3 and 5" }
```

Keys always appear in this order. `code` is the stable, machine-readable contract; `message` is the
framework text kept only for compatibility, so clients must not parse it.

## Constraint to code

| Bean Validation constraint                 | `code`                      | `params`                         |
|--------------------------------------------|-----------------------------|----------------------------------|
| `NotNull`, `NotBlank`, `NotEmpty`          | `VALIDATION_REQUIRED`       | none                             |
| `Size`, `Length` (value above `max`)       | `VALIDATION_TOO_LONG`       | `max`                            |
| `Size`, `Length` (value below `min`)       | `VALIDATION_TOO_SHORT`      | `min`                            |
| `Min`, `DecimalMin`                        | `VALIDATION_OUT_OF_RANGE`   | `min`                            |
| `Max`, `DecimalMax`                        | `VALIDATION_OUT_OF_RANGE`   | `max`                            |
| `PositiveOrZero`                           | `VALIDATION_OUT_OF_RANGE`   | `min: 0`                         |
| `Positive`, `Negative`, `NegativeOrZero`   | `VALIDATION_OUT_OF_RANGE`   | none                             |
| `Range`                                    | `VALIDATION_OUT_OF_RANGE`   | `min` and `max`                  |
| `Pattern`, `Email`                         | `VALIDATION_INVALID_FORMAT` | none                             |
| anything else (custom constraints)         | `VALIDATION_INVALID`        | none                             |

## Non-obvious rules

- **Too long vs too short.** `Size` is a single constraint with two failure modes, so the mapper
  inspects the rejected value (string length, collection, map or array size) to pick the code. The
  value is used only for that decision and is never copied into the response.
- **Method-parameter validation.** For `@Validated` method parameters the framework hands over the
  failed constraint without its descriptor. The limits are then rebuilt from the message arguments
  (Bean Validation sorts them by attribute name, so `max` precedes `min`) and the parameter value
  is passed separately.
- **Unknown constraints never fail the response.** They degrade to `VALIDATION_INVALID` with empty
  params; a missing message becomes `"invalid"`.
- **Adding a constraint type** means adding a `case` in `FieldErrors.classify`, a row in the table
  above and a test in `FieldErrorsTest`.

## Related: two meanings of "staff"

`CommunityRole.isStaffOrAdmin()` (cohort level) is true for `ADMIN`, `GESTOR` and `PROFESSOR`.
`UserIdentity.isStaffOrAdmin()` (gateway level) additionally accepts `PROFESSOR_READ_ONLY`. The first
decides who may moderate or edit third-party content; the second is a coarse "teaching staff" gate.
Do not substitute one for the other. Both are covered by `CommunityRoleTest` and
`UserIdentityRolesTest`.
