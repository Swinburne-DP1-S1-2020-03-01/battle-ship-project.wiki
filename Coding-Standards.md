## Coding standards
* Give summary for what does the code do in comments and why is it there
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

The following example uses explicit typing in a foreach statement.
