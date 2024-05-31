# The LinkedInProfile Class

## Constructor
**Description**: Initializes a new instance of the `LinkedInProfile` class.

**Parameters**:
- `Object`: The JSON data object containing profile details.
  - `title.text` (String): The name of the profile.
  - `navigationUrl` (String): The profile URL.
  - `trackingUrn` (String): The tracking URN.
  - `entityCustomTrackingInfo.memberDistance` (String): The connection status.
  - `entityUrn` (String): The entity URN.
  - `insightsResolutionResults` (Object): The insights resolution results.
  - `primarySubtitle.text` (String): The primary subtitle.
  - `secondarySubtitle.text` (String): The secondary subtitle.
  - `bserpEntityNavigationalUrl` (String): The BSERP entity navigational URL.
- `linkedInAPIClass`: An instance of the linkedInAPIClass.

**Example**
```js
const jsonData = {
    title: { text: "John Doe" },
    navigationUrl: "https://www.linkedin.com/in/johndoe",
    trackingUrn: "urn:li:member:123456",
    entityCustomTrackingInfo: { memberDistance: "OUT_OF_NETWORK" },
    entityUrn: "urn:li:fsd_profile:123456",
    insightsResolutionResults: {},
    primarySubtitle: { text: "Software Engineer" },
    secondarySubtitle: { text: "LinkedIn" },
    bserpEntityNavigationalUrl: "https://www.linkedin.com/in/johndoe"
};
const profile = new LinkedInProfile(jsonData, apiInstance);
```

## getContactInfo
**Description**: Attempts to get the contact information for the person.

**Returns**: 
- `Promise<Object>`: A promise that resolves to the contact information, including websites, email address, phone numbers, WeChat contact info, Twitter handles, and instant messengers.

**Example**
```js
const contactInfo = await profile.getContactInfo();
console.log(contactInfo);
```

## parseServices
**Description**: Parses specific services offered, contained in the 'simpleInsight' section of 'insightsResolutionResults'.

**Parameters**:
- `Array<Object>`: An array of insights objects.

**Returns**: 
- `string`: The parsed services as a string.

**Example**
```js
const services = profile.parseServices(insights);
console.log(services);
```

## getConnections
> [!NOTE]  
> The degrees of connection can be `(1 | 2 | 3)[]`
**Description**: Retrieves the connections for the profile.

**Parameters**:
- `number[]`: An array specifying the connection degrees.
- `number?`: The limit on the number of results to return (default is 1000).

**Returns**: 
- `Promise<any[]>`: A promise that resolves to an array of connections.

**Example**
```js
const connections = await profile.getConnections([1, 2], 500);
```

### makeConnection
**Description**: Sends a connection request to this person.

**Parameters**:
- `string`: A custom message to include with the connection request.

**Returns**: 
- `Promise<any>`: A promise that resolves to the response from LinkedIn.

**Example**
```js
const response = await profile.makeConnection("I'd like to connect with you on LinkedIn.");
console.log(response);
```