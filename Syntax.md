# Overall Structure
X-Babyscript tries to be different from XML, but ultimately, it's still based around trees of elements with things like comment nodes and text nodes.

## Elements
Just like in XML, elements in X-Babyscript have a name, maybe a list of attributes, and maybe a list of children.

### Children
You write the name of the element first. If it has children, you put those between curly braces (a bit like a code block), and if it has no children, you put a semicolon.

_Example_
```
root_node
{
    first_child;
    second_child
    {
        grand_child;
    }
    third_child;
}
```
```xml
<root_node>
    <first_child />
    <second_child>
        <grand_child />
    </second_child>
    <third_child />
</root_node>
```

### Attributes
If an element has attributes, you put the attribute list in parentheses between the element's name and its children. Attributes are comma-separated and have the format `name:value`. If an element has no attributes, you can have empty parentheses, or (as above) just omit the list entirely.

_Example_
```
with_attributes_and_children(value: 'String Literal', name:'Harry')
{
    with_attributes(value: 5);
    no_attributes;
    also_no_attributes();
}
```
```xml
<with_attributes_and_children value="'String Literal'" name="'Harry'">
    <with_attributes value="5" />
    <no_attributes />
    <also_no_attributes />
</with_attributes_and_children>
```

Where X-Babyscript differs fundamentally from XML is that attribute values are treated as expressions in the MD scripting language by default. In the above example, both the attributes we specified are valid expressions (a number literal and a string literal), but there are many cases where you have to write an attribute value that isn't a valid expression. For these cases, you can wrap the value in doublequotes, and the compiler won't try to parse it as an expression.

_Example_
```
foo(bar: "This would never be a valid MD expression!", baz: $spam);
```
```xml
<foo bar="This would never be a valid MD expression!" baz="$spam" />
```

## Comments
Comments are fully-qualified nodes in X-Babyscript, and so you can only put them where you can put any other kind of node. However, the syntax for comments is C-like. Comments are always compiled into the resulting XML document.

_Example_
```
container
{
    // I'm a single-line comment!
    /* I'm a multi-line comment
    which spans multiple lines! */
}
```
```xml
<container>
    <!-- I'm a single-line comment!-->
    <!-- I'm a multi-line comment
    which spans multiple lines! -->
</container>
```

## Text nodes
In X-Babyscript, whitespace is ignored, and obviously arbitrary text is not allowed in the same way it is in XML. However, you can insert text nodes by writing a double-quote string followed by a semicolon.

_Example_
```
container
{
    foo;
    "Here's a text node!";
    bar;
}
```
```xml
<container>
    <foo />Here's a text node!<bar />
</container>
```

# Further Reading
This covers all the most basic elements of syntax in X-Babyscript, however, there's still more to see. The language offers a number of shortcuts to make life easier, which you can find on other pages in the sidebar.