This page describes the NQL Language, originally described in [TryGhost/Ghost#5463](https://github.com/TryGhost/Ghost/issues/5463).

Table of Contents:
- [Summary](#summary)
- [Differences from GQL](#diffs)
- [Examples](#examples)

---

<a id="summary"></a>
## Summary

The goal of the NQL language is to be a powerful, simple-to-contruct, string-based query format that represents any valid MongoDB query object and works as a valid `filter` strategy in the [JSONAPI Spec](http://jsonapi.org/format/#fetching-filtering). 

The language is designed to work in many contexts:
  - HTTP / URI
  - Method Call (ES5/ES6)
  - Handlebars helper

<a id="diffs"></a>
## Differences from GQL


<a id="examples"></a>
## Examples

Here is a separate [Gist](https://gist.github.com/ErisDS/f516a859355d515aa6ad) outlining some example queries in HTTP, method call & get helper form: https://gist.github.com/ErisDS/f516a859355d515aa6ad.