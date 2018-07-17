This page describes the NQL Language, originally described in [TryGhost/Ghost#5463](https://github.com/TryGhost/Ghost/issues/5463).

Table of Contents:
- [Summary](#summary)
- [Proposal](#proposal)
- [Syntax](#syntax)
- [Examples](#examples)

---

## Summary

The goal of the NQL language is to be a powerful, simple-to-contruct, string-based query format that represents any valid MongoDB query object and works as a valid `filter` strategy in the [JSONAPI Spec](http://jsonapi.org/format/#fetching-filtering). 

The language is designed to work in many contexts:
  - HTTP / URI
  - Method Call (ES5/ES6)
  - Handlebars helper

By converting to MongoDB query objects, it is possible to support a very powerful array of queries/filters whilst only needing minimal implementation.


<a id="proposal"></a>
## Proposal

Adding advanced filtering to JSONAPI via a top-level `filter` parameter which accepts a string representation of an MongoDB query object, highly optimised for the kinds of queries which we expect will be common to Ghost, but flexible enough to grow outside of anticipated use cases.

### Top-Level Filter Parameter

A top-level `filter` parameter will provide advanced querying capabilities available in varying contexts in a standard way, such that the parameter's value is always a string:

 - HTTP: `GET /api/posts?limit=5&filter=???`
 - Method Call: `api.posts.browse({limit: 5, filter: '???'})`
 - Handlebars Helper: `{{#get "posts" limit="5" filter="???"}}`

Careful handling of quotes, and the ability to URL encode are a requirement.

 - Pojo Example: 

```
apiOptions = {
   filter: 'slug:-' + slug + '+published_at:' + op + '\'' + publishedAt + '\'
};
```

 - Pojo ES6 Example: 
```
apiOptions = {
   filter: `slug:-${slug}+published_at:${op}'${publishedAt}'`
};
```


### NQL Requirements

The key requirement of NQL is to parse values which can represent a [MongoDB query object](https://docs.mongodb.com/manual/reference/operator/query/). The fundamentals of this proposal are therefore the definition of a language which fits Ghost's use cases and can be converted into MongoDB JSON.

MongoDB Query capabilities are extensive. To start with, the focus for Ghost is on supporting logical **and** & **or** combinations, comparisons using **equals**, **greater than** & **less than** (with support for **not**). The importance of the relation between Post & Tags also drives the need to support **in**.

#### Filter Anatomy

An individual filter clause is composed of 3 parts, the **property** that is being filtered, the **operator** and the **value**. Filters need to be combined in groups of **or** & **and** rules. 

The **property** needs to support aliasing: e.g. `tag` currently really means `tag.slug`. 

The **operators** need to include equals, not equals, and numerical comparisons. 

The **values** are strings, numbers, nulls etc that are matched/compared against.

#### Filter Style / Syntax

There are a number of common styles for combining properties, operators and values into expressions. This proposal borrows heavily from the style used in GitHub, Gmail & Slack amongst others: E.g.`label:api` or `from:-hannah` or `stars:<10`. 

The syntax of this style is the use of property-operator-value triplets in the form: <strong>property:<em>operator</em>value</strong>, where the colon is a separator, and operator is optional. 

This syntax is short and compact for the common use cases in Ghost, for example: `featured:true`, `tags:photo`, `author:john`, `image:-null`, `posts.count:>10`

This syntax is also flexible enough to be extended to support multiple complex expressions by combining the property-operator-value triplets together with other symbols to represent **and** & **or.** Following on from using `-` for negation, the proposal is to use `+` for **and** as well as `,` for **or** e.g:  `featured:true+tags.count:>10`, `tags:photo,tags:video`.

This is then used inside of the `filter=""` parameter, E.g: 
-   HTTP: `GET /api/posts?limit=5&filter=tags:photo,featured:true`
-   Method Call: `api.posts.browse({limit: 5, filter: "tags:photo,featured:true"})`
-   Get Helper: `{{#get "posts" limit="5" filter="tags:photo,featured:true"}}`

<a id="syntax"></a>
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
    -   Cannot start with `-` but may contain it
    -   Cannot contain any of these symbols: `'"+,()><=[]` unless they are escaped
    -   Cannot contain whitespace
-   a **string** surrounded by single quotes
    -   Any character except a single or double quote surrounded by single quotes
    -   Single or Double quote *_MUST *_be escaped*
    -   Can contain whitespace
    -   A string can contain a date any format that can be understood by `new Date()`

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



<a id="examples"></a>
## Examples

Here is a separate [Gist](https://gist.github.com/ErisDS/f516a859355d515aa6ad) outlining some example queries in HTTP, method call & get helper form: https://gist.github.com/ErisDS/f516a859355d515aa6ad, feel free to suggest more example use cases in the comments.
