# request-micro [![npm][npm-image]][npm-url]

[npm-image]: https://img.shields.io/npm/v/request-micro.svg
[npm-url]: https://npmjs.org/package/request-micro

This library is a fork from the the very well done [simple-get](https://github.com/feross/simple-get)

## features

This module is designed to be the lightest possible wrapper on top of node.js `http`, but supporting:

- follows redirects
- supports HTTPS
- supports convenience `url` key so there's no need to use `url.parse` on the url when specifying options

All this in < 100 lines of code.

## install

```
npm install request-micro
```

## differences

The `simple-get` is a raw request handler (also a bit misnamed, as it handles most common HTTP methods). It has a `concat` method that will handle reading the response stream for you, and returns it as the 3rd param to the callback. This library assumes that the standard use case is that you want to read the response body, and that raw response handling is *less common*.

With that in mind.

## usage





### simple GET request

Doesn't get easier than this:

```js
var request = require('request-micro')

request('http://example.com', function (err, res, data) {
  if (err) throw err
  console.log(res.statusCode) // 200
  console.log(data) // Buffer('this is the server response')
})
```

### getting the raw response

For working with streams

```js
var request = require('request-micro')

request('http://example.com', function (err, res) {
  if (err) throw err
  console.log(res.statusCode) // 200
  res.pipe(process.stdout) // `res` is a stream
})
```

### POST, PUT, PATCH, HEAD, DELETE support

For `POST`, call `request.post` or use option `{ method: 'POST' }`.

```js
var request = require('request-micro')

var opts = {
  url: 'http://example.com',
  body: 'this is the POST body'
}
request.post(opts, function (err, res, data) {
  if (err) throw err
  console.log(data) // Buffer('this is the server response')
})
```

A more complex example:

```js
var request = require('request-micro')

request({
  url: 'http://example.com',
  method: 'POST',
  body: 'this is the POST body',

  // request-micro accepts all options that node.js `http` accepts
  // See: http://nodejs.org/api/http.html#http_http_request_options_callback
  headers: {
    'user-agent': 'my cool app'
  }
}, function (err, res, data) {
  /* handle response */
})
```

### JSON Handling

You can serialize/deserialize request and response with JSON:

```js
var request = require('request-micro')

var opts = {
  method: 'POST',
  url: 'http://example.com',
  body: {
    key: 'value'
  },
  json: true
}
request.concat(opts, function (err, res, data) {
  if (err) throw err
  console.log(data.key) // `data` is an object
})
```
