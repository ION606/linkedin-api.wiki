## wait
**Description**: Pauses execution for a specified number of milliseconds.

**Parameters**:
- `number`: The number of milliseconds to wait.

**Returns**: 
- `Promise<number>`: A promise that resolves after the specified time.

**Example**
```js
await wait(1000); // Pauses execution for 1 second
```

## randomIntFromInterval
**Description**: Generates a random integer within a specified range.

**Parameters**:
- `number`: The lower bound of the range.
- `number`: The upper bound of the range.

**Returns**: 
- `number`: A random integer between the lower and upper bounds.

**Example**
```js
const randomNumber = randomIntFromInterval(1, 10); // Generates a random number between 1 and 10
```

## inRange
**Description**: Checks if a given number is within a specified range.

**Parameters**:
- `number`: The number to check.
- `number`: The minimum value of the range.
- `number`: The maximum value of the range.

**Returns**: 
- `boolean`: A boolean indicating whether the number is within the range.

**Example**
```js
const isWithinRange = inRange(5, 1, 10); // Returns true if 5 is between 1 and 10
```

## parseIncludedData
**Description**: Dynamically creates class instances based on the type of data included.

**Parameters**:
- `Array<Object>`: An array of objects to be processed.
- `linkedInAPIClass`: Reference to the API class.
- `boolean`: Whether to exclude generic objects.

**Returns**: 
- `[SocialActivityCounts | Group | Company | GenericEntity]`: An array of instances of `SocialActivityCounts`, `Group`, `Company`, or `GenericEntity`.

**Example**
```js
const includedData = [...]; // Array of data objects
const apiRef = new linkedInAPIClass();
const result = parseIncludedData(includedData, apiRef, false);
```