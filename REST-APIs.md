## Richardson Maturity Model
https://martinfowler.com/articles/richardsonMaturityModel.html

BUT not Level 3 as described here. It was more intended for HTML forms in responses.

## GET body
GET with a body is not properly part of the HTTP spec - some libs will reject the request or prevent body being set. Better to avoid.

## GET query too long
Use POST. _[-- eventually QUERY?]_

## Security 
Sensitive data should not be in the URL - these are often logged by web servers