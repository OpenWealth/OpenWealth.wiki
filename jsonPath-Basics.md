JSONPath is a query language for JSON, similar to XPath for XML. It lets you navigate and extract values from JSON documents using path expressions. Arrays are accessed with indices (`[0]`, `[1]`, etc.), ranges (`[0:2]`), or wildcards (`[*]`).


## JSONPath Basics
- **Root**: `$` → the root of the JSON document.  
- **Dot notation**: `$.store.book` → access a property.  
- **Bracket notation**: `$['store']['book']` → alternative property access.  
- **Wildcard**: `[*]` → select all elements in an array.  
- **Recursive descent**: `$..author` → search for all `author` fields at any depth.  

## Examples with Arrays

Given JSON:
```json
{
  "store": {
    "book": [
      { "title": "Book A", "price": 8.95 },
      { "title": "Book B", "price": 12.99 },
      { "title": "Book C", "price": 22.99 }
    ]
  }
}
```

### Access by Index
- `$.store.book[0].title` → `"Book A"`  
- `$.store.book[1].price` → `12.99`

### Access by Range
- `$.store.book[0:2].title` → `["Book A", "Book B"]`  

### Access All Elements
- `$.store.book[*].title` → `["Book A", "Book B", "Book C"]`  

### Filtered Access
- `$.store.book[?(@.price > 10)].title` → `["Book B", "Book C"]`  

## Takeaway
- **Use `[index]` for specific elements**, `[start:end]` for slices, and `[*]` for all.  
- **Filters** (`[?()]`) let you query based on conditions.  
- JSONPath is widely supported in tools like AWS Step Functions, Spectral, and API testing frameworks.  

References:
- https://codingtechroom.com/question/-iterate-large-json-array-jsonpath/
- https://zappysys.com/blog/jsonpath-examples-expression-cheetsheet/
- https://bump.sh/blog/how-to-use-json-path/