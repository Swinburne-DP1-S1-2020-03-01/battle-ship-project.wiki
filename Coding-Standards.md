<!-- * Give summary for what does the code do in comments and why is it there -->
### Naming standards
This naming convention is adopted from [ktaranov / naming-convention](https://github.com/ktaranov/naming-convention/blob/master/C%23%20Coding%20Standards%20and%20Naming%20Conventions.md)
| Object Name               | Notation   | Length | Plural | Prefix | Suffix | Abbreviation |
|:--------------------------|:-----------|-------:|:-------|:-------|:-------|:-------------|
| Class name                | PascalCase |    128 | No     | No     | Yes    | No           |
| Constructor name          | PascalCase |    128 | No     | No     | Yes    | No           |
| Method name               | PascalCase |    128 | Yes    | No     | No     | No           |
| Method arguments          | camelCase  |    128 | Yes    | No     | No     | Yes          |
| Local variables           | camelCase  |     50 | Yes    | No     | No     | Yes          |
| Constants name            | PascalCase |     50 | No     | No     | No     | No           |
| Field name                | camelCase  |     50 | Yes    | No     | No     | Yes          |
| Properties name           | PascalCase |     50 | Yes    | No     | No     | Yes          |
| Delegate name             | PascalCase |    128 | No     | No     | Yes    | Yes          |
| Enum type name            | PascalCase |    128 | Yes    | No     | No     | No           |

### Layout Conventions
- Use the default Code Editor settings (smart indenting, four-character indents, tabs saved as spaces).
- Write only one statement per line.
- Write only one declaration per line.
- If continuation lines are not indented automatically, indent them one tab stop (four spaces).
- Add at least one blank line between method definitions and property definitions.
- Use parentheses to make clauses in an expression apparent, as shown in the following code.
```
if ((val1 > val2) && (val1 > val3))
{
    // Take appropriate action.
}
```
### Commenting Conventions
* Place the comment on a separate line, not at the end of a line of code.
* Begin comment text with an uppercase letter.
* End comment text with a period.
* Insert one space between the comment delimiter (//) and the comment text, as shown in the following example.
```
// The following declaration creates a query. It does not run
// the query.
```

### Language Guidelines
#### String Data Type
- Use **string interpolation** to concantenate short strings, as shown in the following code.
```
string displayName = $"{nameList[n].LastName}, {nameList[n].FirstName}";
```
- To append strings in loops, especially when you are working with large amounts of text, use a StringBuilder object.
```
var phrase = "lalalalalalalalalalalalalalalalalalalalalalalalalalalalalala";
var manyPhrases = new StringBuilder();
for (var i = 0; i < 10000; i++)
{
    manyPhrases.Append(phrase);
}
//Console.WriteLine("tra" + manyPhrases);
```
#### Implicitly Typed Local Variables
- Use implicit typing for local variables when the type of the variable is obvious from the right side of the assignment, or when the precise type is not important.
- Do not use var when the type is not apparent from the right side of the assignment.
- Do not rely on the variable name to specify the type of the variable. It might not be correct.
- Avoid the use of var in place of dynamic.
- Use implicit typing to determine the type of the loop variable in for loops.
```
var phrase = "lalalalalalalalalalalalalalalalalalalalalalalalalalalalalala";
var manyPhrases = new StringBuilder();
for (var i = 0; i < 10000; i++)
{
    manyPhrases.Append(phrase);
}
//Console.WriteLine("tra" + manyPhrases);
```
- Do not use implicit typing to determine the type of the loop variable in foreach loops.

### Unsigned Data Type
#### Integer vs Unsigned
Use int rather than unsigned types.

#### Arrays
Use the concise syntax when you initialize arrays on the declaration line.
```
// Preferred syntax. Note that you cannot use var here instead of string[].
string[] vowels1 = { "a", "e", "i", "o", "u" };

// If you use explicit instantiation, you can use var.
var vowels2 = new string[] { "a", "e", "i", "o", "u" };

// If you specify an array size, you must initialize the elements one at a time.
var vowels3 = new string[5];
vowels3[0] = "a";
vowels3[1] = "e";
// And so on.
```

- Simplify your code by using the C# using statement. If you have a try-finally statement in which the only code in the finally block is a call to the Dispose method, use a using statement instead.

```
// This try-finally statement only calls Dispose in the finally block.
Font font1 = new Font("Arial", 10.0f);
try
{
    byte charset = font1.GdiCharSet;
}
finally
{
    if (font1 != null)
    {
        ((IDisposable)font1).Dispose();
    }
}

// You can do the same thing with a using statement.
using (Font font2 = new Font("Arial", 10.0f))
{
    byte charset = font2.GdiCharSet;
}
```

#### && and || Operators
- To avoid exceptions and increase performance by skipping unnecessary comparisons, use && instead of & and || instead of | when you perform comparisons, as shown in the following example.

```
Console.Write("Enter a dividend: ");
var dividend = Convert.ToInt32(Console.ReadLine());

Console.Write("Enter a divisor: ");
var divisor = Convert.ToInt32(Console.ReadLine());

// If the divisor is 0, the second clause in the following condition
// causes a run-time error. The && operator short circuits when the
// first expression is false. That is, it does not evaluate the
// second expression. The & operator evaluates both, and causes 
// a run-time error when divisor is 0.
if ((divisor != 0) && (dividend / divisor > 0))
{
    Console.WriteLine("Quotient: {0}", dividend / divisor);
}
else
{
    Console.WriteLine("Attempted division by 0 ends up here.");
}
```
#### New Operator
- Use the concise form of object instantiation, with implicit typing, as shown in the following declaration.
```
ExampleClass instance2 = new ExampleClass();
```

- Use object initializers to simplify object creation.
```
// Object initializer.
var instance3 = new ExampleClass { Name = "Desktop", ID = 37414, 
    Location = "Redmond", Age = 2.3 };
```
