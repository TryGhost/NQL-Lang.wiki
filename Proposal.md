Adding advanced filtering to JSONAPI via a top-level `filter` parameter which accepts a string representation of an MongoDB query object, highly optimised for the kinds of queries which are common to Ghost, but flexible enough to grow outside of anticipated use cases.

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
