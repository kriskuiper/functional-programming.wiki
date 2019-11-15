**NOTE: this was my first data cleaning pattern, I updated it later, especially the clean-data function. See [this page](https://github.com/kriskuiper/functional-programming/wiki/Updating-the-data-cleaning-pattern) for the current data cleaning pattern**

To decide on the size of the bubbles in the bubble chart I need an integer that displays one value (could be size, length, width or something but it has to be one value and not length on one item and width on the other). I therefore decided that first, I had to format the sizes of each object in such a way that it is usable. First I came up with the following:

```js
export default function(size) {
	return size
		.split('cm')[0]
		.split(' ')
		.filter(character => character !== 'x')
		.reduce((volume, currentValue) => {
			return volume * Number(currentValue)
		}, 1)
}
```

The above code however did not cover all of the million edge cases in the data. I then decided that I only needed the length of every item. I wrote a format function so I could be able to parse the size through a number of functions:

```js
export default function(...functions) {
	return (text) => functions.reduce((value, currentFunction) => {
		return currentFunction(value)
	}, text)
}
```

The above function can take a number of functions as it's argument and returns a function which in turn can take the text to parse as it's argument. The text gets parsed through the functions and the end result is a parsed text. Since I had to format the size, I can use the format function for that:

```js
/**
* @description Parses the size to a series of functions to format a size
* @param {string} size The full size string, something very dirty
* @returns a number that is the size or null if the size is neglected while formatting
**/
export default function(size) {
	if (!size) {
		return
	}

	return format(
		textToLowerCase,
		replaceUnknownSize,
		fixCharacters,
		trimAllWhiteSpace,
		checkFirstCharacter,
		checkForLength,
		replaceMathematicalCharacters,
		resetRemainingSize,
		convertToNumber,
	)(size)
}
```

The above function returns a formatted size or null if in the end the size has nothing that indicates length. Now that we have the formatting of the size in place, we can start by formatting a year for every item. That is done by the `formatDateForResult` function:

```js
export default function(timestamp) {
	if (!timestamp) {
		return
	}

	return new Date(timestamp).getFullYear()
}
```

It takes a timestamp (i.e. 1-1-1900) as it's argument and returns a year (i.e. 1900). We can use `formatLengthForResult` and `formatYearForResult` in a `cleanData` function. Since we need a kind of yearly based sorting the `cleanData` function needs to give us an object where all results are put in year-based arrays:

```js
/**
@description beautifies raw ugly data
@param {array} data raw data
@returns {object} a newItems object with years as keys, each key has
an array with results
*/

export default function(data) {
	return data
		.map(item => ({
			title: item.title && item.title.value,
			img: item.img && item.img.value,
			size: item.size && formatLengthForResult(item.size.value),
			year: item.year && formatYearForResult(item.year.value)
		}))
		.filter(item => {
			return item.size !== null
		})
		.reduce((newItems, currentItem) => {
			const hasYear = newItems[currentItem.year]

			if (!hasYear) {
				newItems[currentItem.year] = []
			}

			newItems[currentItem.year].push(currentItem)

			return newItems
		}, {})
}
```

The above function returns an object like:

```js
{
  1906: [
    { /* result */ },
    // etc
  ],
  1910: [
    { /* result */ },
    // etc
  ],
}
```

We could even distill the above object even further by putting every result from 1900 - 2000 in a '20e eeuw' like array. That's something I will be working on today.