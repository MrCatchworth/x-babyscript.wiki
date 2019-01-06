As in any scripting engine, variable assignment via the `set_value` element is an extremely common occurrence in MD scripting. X-Babyscript provides several additional node types that compile into these `set_value` elements.

Note that double-quote strings can't be used in these assignments; the left hand of the assignment has to be a valid chain of property lookups, and the right hand must be a valid expression.

### Regular assignment
```
$mylist.{$i} = 'List element';
```
```xml
<set_value name="$mylist.{$i}" exact="'List element'" />
```

### Addition assignment
```
$score += 100;
```
```xml
<set_value name="$score" exact="100" operation="add" />
```

### Subtraction assignment
```
$tokensLeft.{1} -= 3;
```
```xml
<set_value name="$tokensLeft.{1}" exact="3" operation="subtract" />
```

### Increment
```
$kills++;
```
```xml
<set_value name="$kills" operation="add" />
```

### Decrement
```
$cookiesLeftInTheJar--;
```
```xml
<set_value name="$cookiesLeftInTheJar" operation="subtract" />
```