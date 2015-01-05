Cross origin policy can be use in order to perform AJAX request on other origin.
Here is a doc on what is an origin : 

## Server headers
- The server needs to send a header to perform the request:
- The server also needs to detail which tags are allowed to read in the response with the header: 
`Access-Control-Expose-Headers: ETag`