Cross origin policy can be use in order to perform AJAX request on other origin. It is well explained in this article on [Mozilla developer Network - CORS](https://developer.mozilla.org/fr/docs/HTTP/Access_control_CORS)
Here is a doc on what is an origin : [MDN - Origin](https://developer.mozilla.org/fr/docs/Web/JavaScript/Same_origin_policy_for_JavaScript)

## Server headers
- The server needs to send a header to perform the request:
- The server also needs to detail which tags are allowed to read in the response with the header: 
`Access-Control-Expose-Headers: ETag`

## 8< IE <10

In IE they use `XDomainRequest`, which does not send cookies as `XmlHttpRequest` does. [MSDN](http://blogs.msdn.com/b/ieinternals/archive/2010/05/13/xdomainrequest-restrictions-limitations-and-workarounds.aspx)

## Send Cookie

In order to include cookies as part of the request, you need to set the `XMLHttpRequest` ’s `withCredentials` property to true.

The server must also enable credentials by setting the `Access-Control-Allow-Credentials` response header to `true` and the `Access-Control-Allow-Origin` to the request host url.

## Express middlewars 

```javascript
//CORS middleware
const allowCrossDomain = (req, res, next) => {
    res.header('Access-Control-Allow-Origin', '*');
    res.header('Access-Control-Allow-Headers', 'X-Requested-With,Content-Type');
    res.header('Access-Control-Allow-Methods', 'POST,PUT,GET,OPTIONS,DELETE');
    res.header('Content-Type', 'application/json');
    next();
}
app.use(allowCrossDomain);

```