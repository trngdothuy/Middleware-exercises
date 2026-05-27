## Exercise 1

### Write a tiny Express application. You must write two separate middlewares.

#### Requirements:

- There must be an endpoint which handles POST requests.
- A middleware should look for a header with name `X-Username`. If this is set, it will modify `req` to add a `username` property set to this value. If it is not set, the property should be set to `null`.
- A middleware should parse the request POST body as a JSON array. It should modify `req` to add a `body` property to this value. If the POST body was not a JSON array, or the array contains non-string elements, it should reject the request.
- The response should look like:
```
You are authenticated as Ahmed.

You have requested information about 4 subjects: Birds, Bats, Lizards, Bees.
```

or

```
You are not authenticated.

You have requested information about 1 subject: Bees.
```
or

```
You are authenticated as Gemma.

You have requested information about 0 subjects.
```

You can test your application by running some `curl` commands like:

```
% curl -X POST --data '["Bees"]' -H "X-Username: Ahmed" http://localhost:3000
You are authenticated as Ahmed.

You have requested information about 1 subject: Bees.
```

## Exercise 2

Make a copy of your previous middleware application.

Delete the middleware you wrote that handles the JSON request POST body.

Switch to instead the JSON middleware built in to Express.

Debug why the curl command suggested in the previous exercise doesn’t work. Fix this problem by modifying the curl command.
