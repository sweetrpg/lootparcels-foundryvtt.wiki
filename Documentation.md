# Breakdown of a parcel item

Each line of the journal that is marked as parcel contains an item. There are three different ways to
specify the item, which are covered here.

## Item link

An item link entry will look something like this:

```
@UUID[...]{Light sword} q=1d3
```

This type of entry is the recommended way of populating your parcels. Item links mean that all the item
data can be copied to the actor.

## Free text

A free text entry will look something like this:

```
Parts q=1d10
```

This type of entry allows you to create ad-hoc items on the actor. No lookup is performed, so you don't get
any information about the item, because this type of entry only knows the item's name. The module will
attempt to do the right thing in creating the item. You can provide modifiers (see below) to influence
or coerce how the item is created.

## Directive

A directive is a text token that starts with the character `$` and is followed immediately by alphanumeric
characters with no spaces. A directive entry will look something like this:

```
$currency gp q=1d100
```

There is a common directive that works for most game systems, but for the most part, using Loot Parcels in a
particular system may enable other directives (see below).

## Modifiers

Parcel items can also include zero or more optional modifiers, in the form of key/value pairs separated by an
equal sign (`=`), for example, `q=3`. The currently supported modifiers are described below.

| Modifier | Value | Description |
| - | - | - |
| `quantity` or `q` | `number` or die spec | Specifies a quantity for the parcel item. If omitted, the quantity defaults to 1. Supports using a die spec. |
| `level` or `l` | `number` or die spec | Indicates the level of the parcel item. If omitted, the level defaults to 1. Supports using a die spec. |
| `type` | any | Allows you to specify the type of a parcel item. This is usually needed when using the free text form. |
| `stacked` | `boolean` | Specifies that you want the item added to the actor by stacking with any existing items of the same name instead of creating a new instance. |
