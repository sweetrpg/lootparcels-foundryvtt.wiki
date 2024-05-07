# Directives

Directives are the first part of each line in a parcel, indicating what type of item is in the parcel.
A directive begins with a `$` (you know, for loot).

Some directives support additional arguments. An optional argument is enclosed in square brackets, like `[this]`,
whereas a required argument is enclosed in angle brackets, like `<this>`. Arguments are explained in the
description for the directive.

| Directive | Arguments | System | Description |
| - | - | - | - |
| `$parcel` | None | All | Marks the journal page as a loot parcel |
| `$currency` | `[name] <quantity>` | All | This is for money. The `name` is the type of currency, if the system supports more than one kind. If omitted, the default currency for the system is used. `quantity` indicates the amount. |
| `$armor` | `<link>` | All | Armor or shields. |
| `$weapon` | `<link>` | All | A weapon. |
| `$equipment` or `$item` or `$gear` | `<link>` | All | A piece of gear. |
| `$loot` | `<link>` | D&D5e, A5e | Miscellaneous items, like trinkets. |
| `$tool` | `<link>` | D&D5e, A5e | Tools and items use to support other activities. |
| `$container` | `<link>` | D&D5e, A5e | Something that can hold other items. |
| `$consumable` | `<link>` | D&D5e, A5e, The One Ring | Anything that can be used up, like ammo, potions, scrolls, etc. |
| `$ammo` or `$ammunition` | `<link>` | Shadow of the Demon Lord | Stuff for your weapon. |
| `$iotum` | `<link>` | Cypher System | A specific type of iotum. |
| `$parts` | `<quantity>` | Cypher System | A quantity of parts. |
| `$cypher` | `<link>` | Cypher System | A cypher. |
| `$artifact` | `<link>` | Cypher System | An artifact. |

As a best practice, use a link (it looks something like `@UUID[<id>]{name}` in the editor)
for the parcel item instead of a plain text name. Using a link allows Loot Parcels to copy all relevant information about the
item to the character when the parcel is dropped on them. If you use text, the mod will do its best to create the
appropriate item on the character, but it usually won't have all the useful information that you want.

Where `quantity` is used, either in an argument or modifier (see below), a die spec can be provided to generate
a random amount of that item. It's worth noting that some items you want to have stacked (i.e., if the character already
has a quantity of the item, you just want the quantity to increase) as opposed to creating a new entry on the Actor
sheet. For some systems, this is the difference between using `$item` and `$consumable`. And some systems do not support
`$ammo`, so you probably want to use `$consumable` instead.

## Modifiers

Parcel items can also include zero or more optional modifiers, in the form of key/value pairs separated by an
equal sign (`=`), for example, `q=3`. The currently supported modifiers are described below.

| Modifier | Description |
| - | - |
| `q` | Specifies a quantity for the parcel item. If omitted, the quantity defaults to 1. |
| `l` | Indicates the level of the parcel item. If omitted, the level defaults to 1. |
| `t` | Allows you to specify a sub-type of a parcel item. |
