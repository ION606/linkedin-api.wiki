# Logging In
```js
const LAPI = new linkedInAPIClass();
await LAPI.login("pinknodders@pinknodders.lol", "**********");
```
This will get you logged in and create a file called `cookie.txt`, this file will be used in the future to log in.

# Common Errors
### Too Many Redirects
This most likely means you've exceeded some quota for the day/week