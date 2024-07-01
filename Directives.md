When using the directive form of a parcel item entry, the directive is the first part of each line in a parcel.
A directive begins with a `$`.

Some directives support additional arguments. An optional argument is enclosed in square brackets, like `[this]`,
whereas a required argument is enclosed in angle brackets, like `<this>`. Arguments are explained in the
description for the directive.

| Directive | Arguments | System | Description |
| - | - | - | - |
| `$currency` | `<name>` | All | This is for money. The `name` is the type of currency. To specify quantity, use the `q` modifier. |