# Middleware

**Middleware**- Any number  of functions that are invoked by the Express.js routing layer before your final request handler is made.

### How it works

Example:

`app.get('/myroute', function(req,res,next){`

`//Do something`

`next();`

`}, function(req,res){`

`//Do something else`

`}`

`});`

What this is essentially saying is that on our defined route, do soemthing first, then pass it allong to the next function.
