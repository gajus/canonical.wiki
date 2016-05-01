### Use full form of words to name variables

Reason:

There are many ways a word can be abbreviated. Abbreviations save few characters at the cost of obscuring the scannability of the code.

Using words in their full form brings closer to reading a natural language.

Bad example:

```js
(err) => {};
```

Good example:

```js
(error) => {};
```

### Use types to document parameters

Do not use JSDoc to document parameters.

Bad example:

```js
// Runs PhantomJS process to convert/download PDF invoices.
// query must contain:
// cookies - array of cookie objects
// urls - array of pairs { url, file }
export default (query) => {
```

Bad example:

```js
/**
 * Runs PhantomJS process to convert/download PDF invoices. Query must contain:
 * @param {Object[]} cookies
 * @param {Object[]} urls
 */
export default (query) => {
```

Good example:

```js
type TypeUrl = {
    url: string,
    file: string
};

type TypeQuery = {
    cookies: Array<Object>,
    urls: Array<TypeUrl>
};

/**
 * Runs PhantomJS process to convert/download PDF invoices.
 */
export default (query: TypeQuery) => {
```

When a type specific description is need, use `@property` tags, e.g.

```js
/**
 * @property urls List of target sites.
 */
type TypeQuery = {
    cookies: Array<Object>,
    urls: Array<TypeUrl>
};
```