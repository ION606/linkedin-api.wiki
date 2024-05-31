## linkedInAPIClass

### Constructor
**Description**: Initializes a new instance of the `linkedInAPIClass`.

**Parameters**:
- `boolean`: Whether to log all operations.
- `boolean`: Whether to reset cookies.

**Example**
```js
const api = new linkedInAPIClass(true, false);
```

### evade
**Description**: A function to try and trick the LinkedIn API rate limit/bot detector.

**Returns**: 
- `Promise<void>`: A promise that resolves after waiting for a random interval between 2 to 5 seconds.

**Example**
```js
await api.evade();
```

### searchCompanies
**Description**: Searches for companies on LinkedIn based on a keyword.

**Parameters**:
- `string`: The keyword to search for (e.g., "biotechnology").
- `Array<number>?`: An optional array specifying the number of employees.
- `number?`: The limit on the number of results to return (default is 1000).
- `number?`: The starting index for the search (default is 0).
- `boolean?`: Whether to return a list of Company classes or raw JSON (default is true).
- `boolean`: Whether to exclude generic objects (default is false).

**Returns**: 
- `Promise<[SocialActivityCounts | Group | Company | GenericEntity]>`: A promise that resolves to an array of instances.

**Example**
```js
const companies = await api.searchCompanies("biotechnology", undefined, 500, 0, true, false);
```

### getConnections
> [!NOTE]  
> This method is called from the [LinkedInProfile](https://github.com/ION606/linkedin-api/wiki/LinkedInProfile) class

**Description**: Retrieves connections for a specified entity.

**Parameters**:
- `string`: The joined name of the entity.
- `string`: The URN of the entity.
- `number[]`: An array specifying the connection degrees.
- `number?`: The limit on the number of results to return (default is 1000).
- `number?`: The starting index for the search (default is 0).

**Returns**: 
- `Promise<any[]>`: A promise that resolves to an array of connections.

**Example**
```js
const connections = await api.getConnections("entityName", "urn:li:entity:12345", [1, 2], 500, 0);
```

### sendConnectionRequest
> [!NOTE]  
> This method is called from the [LinkedInProfile](https://github.com/ION606/linkedin-api/wiki/LinkedInProfile) class

**Description**: Sends a connection request to a specified LinkedIn member.

**Parameters**:
- `string`: The URN of the member to send the connection request to.
- `string?`: An optional custom message to include with the request.

**Returns**: 
- `Promise<any>`: A promise that resolves to the response from LinkedIn.

**Example**
```js
const response = await api.sendConnectionRequest("urn:li:member:67890", "I'd like to connect with you on LinkedIn.");
```

### searchEmployees
> [!NOTE]  
> This method is called from the [Company](https://github.com/ION606/linkedin-api/wiki/Company) class

**Description**: Searches for employees on LinkedIn based on a keyword.

**Parameters**:
- `string`: The keyword to search for (e.g., "John Appleseed").
- `number?`: The limit on the number of results to return (default is 1000).
- `boolean?`: Whether to return a list of LinkedInProfile classes or raw JSON (default is true).
- `boolean?`: Whether to filter out obfuscated profiles (default is true).
- `Array<string>?`: An optional array specifying current companies.
- `Array<1 | 2 | 3>?`: An optional array specifying the connection degrees to include (defaults to all).

**Returns**: 
- `Promise<LinkedInProfile[]>`: A promise that resolves to an array of LinkedInProfile instances.

**Example**
```js
const employees = await api.searchEmployees("John Appleseed", 50, true, ["1418841"], [1]);
```

### _makeReq
**Description**: Makes a request to the LinkedIn API.

**Parameters**:
- `string`: The request path.
- `boolean?`: Whether the request is for a profile (default is false).
- `boolean?`: Whether to ignore timeout errors (default is false).

**Returns**: 
- `Promise<Buffer | null>`: A promise that resolves to the response data or null on error.

**Example**
```js
const response = await api._makeReq("some/request/path", false, true);
```

### login
> [!CAUTION]  
> If this method throws an error, there is nothing that can be done most of the time, as it is probably a CAPCHA check. A possible workaround is to manually get the `Cookie` header from a request in the browser, then adding it to a `cookie.txt` file yourself for the program to read

**Description**: Logs into LinkedIn using the specified credentials and sets up cookies.

**Parameters**:
- `string`: The username.
- `string`: The password.

**Returns**: 
- `Promise<void>`: A promise that resolves when login is complete.

**Example**
```js
await api.login("user@example.com", "password");
```