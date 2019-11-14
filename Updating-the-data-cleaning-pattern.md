Since I figured out I needed results ordered per century and needed to do something with the empty results I chose to alter my data cleaning pattern a bit. Before, I handled the data in a way that I got results sorted per year in an object. But what I really needed was that the results would be sorted by century. This is how I handled it:

We already [cleaned the results up a bit previously](https://github.com/kriskuiper/functional-programming/wiki/Cleaning-raw-ugly-data). However, some objects had `NaN` as date, since that was the case for only two objects I decided to filter them out using `array.filter`:

```js
// More magic
.filter(item => {
  return !isNaN(item.year) // Counts for two items
})
// More magic...
```

Now that we've got that out of the way we can start to format an object that should look like the following:
```js
const myObject = {
  "1301 - 1400": {
    emptyResults: [],
    results: []
  },
  "1401 - 1500": {
    emptyResults: [],
    results: []
  }
}
```

If we use the above object in d3 we can create a visualization for every century by using data['1301 - 1400] as data for the visualization. This way we can create multiple visualizations for our data.

Anyway, we still have to reduce the array down to an object with the above object as children. `Array.reduce` would be a good fit to get us there since we can create whole new datatypes from an input array (we need an object with key-value pairs). Since reduce still loops over the original array, we have access to every single item in the original array, we need the year to format a range where the object would fit in. Let's format a min and max from the current object's year:

```js
// Floor it to the nearest 100 + 1 (outcome has to be 1901 or something)
function getRangeMin(num) {
  return (Math.floor(num / 100) * 100) + 1
}

// Ceil the year to the nearest 100 (i.e. 2000)
function getRangeMax(num) {
  return Math.ceil(num / 100) * 100
}
```

We can use this in our reducer like so:

```js
const min = getRangeMin(currentItem.year)
const max = getRangeMax(currentItem.year)
```

Now that we've got the min and max range for the current item we can format a range for the object to use. That's simply a function that get's a min and max as arguments and returns a string like: `min - max`:

```js
function formatRange(min, max) {
  return `${min} - ${max}`
}
```

We can also use this in our reducer:

```js
// 'let' because we have to re-bind it, more on that later
let range = formatRange(min, max)
```

Now that we've got everything in place we can start to build our reducer, right? Well, not really. Some objects have years like `1900` which, according to our current logic, would have a min of `1901`, but pushing that object in the results for 1901 - 2000 would be ... dangerous. So we have to take into account an objects' year can be less than min, if so, we have to re-create the range for our new object to use, using the current objects' year as the max:

```js
if(currentItem.year < minRange) {
  rangeKey = formatRangeFromMax(currentItem.year)
}

function formatRangeFromMax(max) {
  return formatRange(getRangeMinFromMax(max), max)
}

function getRangeMinFromMax(max) {
  return max - 99
}
```

Now we have to check if `newItems` already has a key that's equal to the formatted key from the current object (check if key 1901 - 2000 already exists on newItems object). If so, we can push the currentItem to the results of that object, otherwise we have to add a key with the correct values to `newItems`:

```js
const defaultCentury = {
  results: [],
  emptyResults: []
}
// Other magic

// Is there a value bound to newItems["1901 - 2000"]?
const hasRange = centuries[range]

// No? Well, go on and create one then!
if(!hasRange) {
  centuries[range] = defaultCentury
}
```

Now that we also use the objects without a size, we can utilize that by putting the items without a size in the `emptyResults` array of a new newItems object:

```js
if (currentItem.size) {
  addCurrentItemToResults(centuries[range].results, currentItem)
} else {
  addCurrentItemToResults(centuries[range].emptyResults, currentItem)
}

// ...

function addCurrentItemToResults(results, item) {
	return results.push(item)
}
```

Push the `currentItem` to `newItems[rangeKey]` as default and return `newItems` to use in the next reduce loop:

```js
newItems[rangeKey].results.push(currentItem)

return newItems
```

### The full new data cleaning pattern:

```js
export default function(data) {
	return data
		.map(item => ({
			title: item.title && item.title.value,
			img: item.img && item.img.value,
			size: item.size && formatLengthForResult(item.size.value),
			year: item.year && formatYearForResult(item.year.value),
			category: item.subjectLabel && item.subjectLabel.value
		}))
		.filter(item => {
			return !isNaN(item.year) // Deletes two items
		})
		.reduce((centuries, currentItem) => {
			const min = getRangeMin(currentItem.year)
			const max = getRangeMax(currentItem.year)
			let range = formatRange(min, max)
			const defaultCentury = {
				results: [],
				emptyResults: []
			}

			/*
			* If the year (1900) is now less then the min range (i.e. 1901), format
			* the range again but then taking currentItem.year as the max so you get a
			* range like "1801 - 1900", now you can safely put the currentitem in
			* that range.
			*/

			if(currentItem.year < min) {
				range = formatRangeFromMax(currentItem.year)
			}

			const hasRange = centuries[range]

			if(!hasRange) {
				centuries[range] = defaultCentury
			}

			if (currentItem.size) {
				addCurrentItemToResults(centuries[range].results, currentItem)
			} else {
				addCurrentItemToResults(centuries[range].emptyResults, currentItem)
			}

			return centuries
		}, {})
}
```

### The helper functions

```js
function getRangeMin(num) {
	return (Math.floor(num / 100) * 100) + 1
}

function getRangeMax(num) {
	return Math.ceil(num / 100) * 100
}

function getRangeMinFromMax(max) {
	return max - 99
}

function formatRange(min, max) {
	return `${min} - ${max}`
}

function formatRangeFromMax(max) {
	return formatRange(getRangeMinFromMax(max), max)
}

function addCurrentItemToResults(results, item) {
	return results.push(item)
}
```