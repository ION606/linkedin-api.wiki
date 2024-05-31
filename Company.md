# The Company class

### Constructor
> [!NOTE]  
> This constructor is usually called from the `linkedInAPIClass` class, and is structured to work with the response received from the LinkedIn API

**Description**: Initializes a new instance of the `Company` class.

**Parameters**:
- `Object`: The data object containing company details.
  - `title.text` (String): The name of the company.
  - `entityUrn` (String): The entity URN of the company.
  - `navigationUrl` (String): The URL for the company.
- `linkedInAPIClass`: An instance of the linkedInAPIClass.

**Example**
```js
const data = {
    title: { text: "Company Name" },
    entityUrn: "urn:li:fsd_company:123456",
    navigationUrl: "https://www.linkedin.com/company/123456"
};
const company = new Company(data, apiInstance);
```

### getEmployees
**Description**: Gets the employees of a company.

**Parameters**:
- `number?`: The limit on the number of results to return (default is Infinity).
- `boolean?`: Whether to return raw JSON or LinkedInProfile instances (default is false).

**Returns**: 
- `Promise<JSON[] | LinkedInProfile[]>`: A promise that resolves to an array of employees.

**Example**
```js
const employees = await company.getEmployees(100, false);
```

### toObj
**Description**: Converts the company instance to a plain object.

**Returns**: 
- `Object`: An object representation of the company.

**Example**
```js
const companyObj = company.toObj();
console.log(companyObj);
```

### searchEmployees
**Description**: Searches for employees in the company based on a name.

**Parameters**:
- `string`: The name to search for.
- `number?`: The limit on the number of results to return (default is 1000).
- `boolean?`: Whether to return LinkedInProfile instances or raw JSON (default is true).

**Returns**: 
- `Promise<JSON[] | LinkedInProfile[]>`: A promise that resolves to an array of employees.

**Example**
```js
const employees = await company.searchEmployees("John Doe", 50, true);
```

### getInfo
**Description**: Retrieves information about the company.

**Returns**: 
- `Promise<JSON>`: A promise that resolves to the company's information.

**Example**
```js
const info = await company.getInfo();
console.log(info);
```

### checkIfCompleted
**Description**: Checks if the company instance has all necessary parameters.

**Returns**: 
- `boolean`: A boolean indicating whether all necessary parameters are present.

**Example**
```js
const isComplete = company.checkIfCompleted();
console.log(isComplete); // true or false
```

### awaitCompanyURL
> [!TIP]
> This method exists because in order to get the company homepage's URL, you actually have to perform a GET request to their LinkedIn page and JS constructors are not async.

**Description**: Awaits the company's URL and retrieves the website URL.

**Returns**: 
- `Promise<boolean>`: A promise that resolves to a boolean indicating the success of the operation.

**Example**
```js
const success = await company.awaitCompanyURL();
console.log(success); // true or false
```