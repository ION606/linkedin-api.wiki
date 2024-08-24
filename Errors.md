# Errors

## Specific Errors
### CHALLENGE
This signifies that LinkedIn has marked your login attempt as "suspicious" and requires a CAPTCHA to log in. This is not something that can be fixed from the package's end, but a workaround is below:
1. log in through the browser
2. copy the cookie from any request that's user-triggered will do it (like searching or clicking on stuff)
3. paste it into the cookie.txt file
4. re-run the program

### Too many redirects
This usually occurs when LinkedIn changes their endpoints, causing old routes to "ping-pong". Please open an issue with the https://github.com/ION606/linkedin-api/labels/bug tag and I'll try to fix it

## New Errors
please create a new issue with the https://github.com/ION606/linkedin-api/labels/documentation tag and the following info
1. a description of the error
2. minimal code to reproduce the error (please don't forget to remove any login info)