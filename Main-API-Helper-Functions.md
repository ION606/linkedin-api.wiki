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

## findRangeIndex
**Description**: Finds the range index for a given number based on predefined company size ranges.

**Parameters**:
- `number`: The number to find the range index for.

**Returns**: 
- `string`: The range index corresponding to the given number.
- `number`: Returns -1 if the number does not fit any range.

**Example**
```js
const rangeIndex = findRangeIndex(150); // Returns "D"
```

## numsToSizes
**Description**: Converts an array of numbers to a string representing company size ranges.

**Parameters**:
- `Array<number>`: An array of numbers representing company sizes.

**Returns**: 
- `string`: A string representing the company size ranges.

**Example**
```js
const sizes = numsToSizes(10, 50, 200); // Returns "B,C,D"
```

## numToConDegs
**Description**: Converts an array of numbers to a string representing connection degrees.

**Parameters**:
- `Array<1 | 2 | 3>`: An array of numbers representing connection degrees.

**Returns**: 
- `string`: A string representing the connection degrees.

**Example**
```js
const conDegs = numToConDegs([1, 2, 3]); // Returns "F,S,O"
```