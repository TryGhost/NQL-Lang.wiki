## Syntax

#### Filter Expressions

A **filter expression** is a string which provides the **property**, **operator** and **value** in the form <strong>property:<em>operator</em>value</strong>:
- **property** - a path representing the key to filter on
- `:` - separator between **property** and an **operator**-**value** expression  
  -   **operator** is optional, so `:` on its own is roughly `=`
#### Property

Matches: `[a-zA-Z_][a-zA-Z0-9_.]`
-   can contain only alpha-numeric characters and `_`
-   cannot contain whitespace
-   must start with a letter
-   supports `.` separated paths, E.g. `author.name` or `posts.count`
-   is always lowercase, but accepts and converts uppercase

**Filter expressions** can be combined using the following:
-   `+` - represents **and**
-   `,` - represents **or**
-   `(` **filter expression** `)` - overrides operator precedence
#### Operator

The following operators are spec'd for the first version:
-   `-`  - **not** operator
-   `>` - **greater than** operator 
-   `>=` - **greater than or equals** operator
-   `<` - **less than** operator
-   `<=` - **less than or equals** operator
#### Value

Can be one of the following
-   **null**
-   **true**
-   **false**
-   a *_number *_(integer)
-   a **literal** 
    -   Any character string which follows these rules:
    -   Cannot start with `-` or `:` but may contain them
    -   Cannot contain any of these symbols: `'"+,()><=[]` unless they are escaped
    -   Cannot contain whitespace
-   a **string** surrounded by single quotes
    -   Any character except a single or double quote surrounded by single quotes
    -   Single or Double quote *_MUST *_be escaped*
    -   Can contain whitespace
    -   A string can contain a date in the format 'YYYY-MM-DD HH:mm:ss'

Special characters:
-   `:` - **filter expression** separator
-   `+` - *_and *_symbol
-   `,` - *_or *_symbol
-   `(` - left parenthesis (**operator precedence**)
-   `)` - right parenthesis (**operator precedence**)
-   `-`  - **not** operator
-   `>` - **greater than** operator 
-   `>=` - **greater than or equals** operator
-   `<` - **less than** operator
-   `<=` - **less than or equals** operator
-   `[` - left bracket (*_in *_operator)
-   `]` - right  bracket (*_in *_operator)
-   `'` - single quote (*_string *_syntax)
-   `"` - double quote - **NOT PERMITTED UNESCAPED**
### Whitespace rules

Whitespace is not permitted inside of a **property**, or inside a **value** unless the value is surrounded with quotes. Everywhere else, whitespace is ignored and therefore becomes optional.

This allows for whitespace to be used to improve readability if necessary, as any of the following are equivalent and will be accepted.
-   `featured:true+posts.count:>10`, `tags:photo,tags:video`
-   `featured:true + posts.count:>10`, `tags:photo, tags:video`
-   `featured: true + posts.count: >10`, `tags: photo, tags: video`
-   `featured: true + posts.count :> 10`, `tags: photo, tags: video`
