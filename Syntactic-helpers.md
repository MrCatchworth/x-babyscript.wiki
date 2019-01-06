X-Babyscript has a few different shortcuts to further improve the script-writing experience. All of these features work for both compiling and decompiling files.

These shortcuts are hard-coded and are still a work-in-progress - you can find the full data for them in [this file](../blob/master/ConversionProperties.cs).

## Shorthand element names
Certain elements have a shorthand name defined for them. When you write an element's shorthand name in your script, it's compiled into the full name. You can still write the element's full name, of course, if you prefer.

```
if (value:$hullpercent lt 50)
{
    set(name:$flee);
}
```
```xml
<do_if value="$hullpercent lt 50">
    <set_value name="$flee" />
</do_if>
```

## Implied attribute names
Certain elements have an ordered list of attribute names defined for them, called the implied attribute names. For an element that has `n` implied attribute names, you can write up to `n` attributes without names, and the compiler will add each implied attribute in order.

_Example_ - `do_if` has one implied attribute name, `value`:
```
do_if ($price gt 40)
{
    $expensive = true;
}
```
```xml
<do_if value="$price gt 40">
    <set_value name="$expensive" exact="true" />
</do_if>
```

`param` has two implied attribute names, `name` and `value` in that order:
```
param($name, 350km);
```
```xml
<param name="$name" value="350km" />
```

The order you write unnamed attributes only matters in relation to other unnamed attributes - otherwise, the order doesn't matter.

_Example_ - `debug_text` has one implied attribute name, `text`:
```
container
{
    debug_text('Trade run completed', filter:general);
    debug_text(filter:general, 'Trade run completed');
}
```
```xml
<container>
    <debug_text text="'Trade run completed'" filter="general" />
    <debug_text filter="general" text="'Trade run completed'" />
</container>
```

## Case transformations
Elements in MD script always use `snake_case`, however, some people might prefer to write using `camelCase` instead. The conversion tool can transform between these cases for you.

For **decompiling** it is optional, and depends on you supplying the relevant command line argument.

For **compiling**, camel case is _always_ transformed into snake case.

_Example_
```
eventGravidarHasScanned(object:this.ship);
```
```xml
<event_gravidar_has_scanned object="this.ship" />
```