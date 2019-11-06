## Monday (November 4th)
This day we started a new project. We had a briefing in the morning from Rik Herder who builds interactive elements in exhibitions. We can either build a datavisualisation for them or go on and work with our own interesting data. Rik gave us the following question which we can build upon:
1. Build a visualisation that shows what the collection has to offer and where it's from?
2. What kind of materials and techniques is the collection made of?
3. What words are the most common in the collection?
4. What are the most common forms in the collection?
5. You can do something with objects from small to big or the other way around

The last option immediately had my interest. I want to do something with the boat models in the collection, maybe I can add some other kind of similar objects also. I could also compare the boat to other objects in the database and show them in a graph.

Before thinking of a concept I wanted to have my build configuration sorted out. I decided to keep it minimalistic and simple by not using a dev script and using the following build scripts:

```bash
build:js # Builds the javascript bundle by running rollup -c
build:static # Copies static files into /build folder using rsync, excludes any .js files

npm run build # Runs build:js && build:static
```

Here's a visualisation of the build process:
![Image here]()

After I got my build figured out I started to visualize my concept. I think the visualization should show objects from small to big. Also it should point out the aggregate length of the objects. While scrolling down the background should be darkened because if it's bigger it will sink faster. This is what it would kind of look like:

![Add sketch]()

## Thursday (November 5th)
This day was all about cleaning up data, I decided to dive straight into cleaning up the data I needed since the extent (sizes) data was very, very, very dirty. At first I came up with the following:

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

However, the above code was not taking account of the 10.000 edge cases. The above code was built on the ideal situation where a size would always be something like `[length] x [width] x [height]cm`. If there were no height or width, the code would only return the acreage or even one value, which is not wat we want.

After some digging into the data I found out that the pattern that's stated above is the most common pattern though (albeit with or without inches after it) but there were a lot of edge cases. So I decided to go with a sledgehammer approach creating a very functional pipe-like function:

```js
function format(...functions) {
	return (size) => functions.reduce((value, currentFunction) => {
		return currentFunction(value)
	}, size)
}
```

Using this format function I'm able to run the size through a couple of functions to format the size the way I want it, which is only the length. In the end, the `format-length-from-size` function looked something like this:

```js
export default function(size) {
	return format(
		textToLowerCase,
		replaceUnknownSize,
		fixCharacters,
		replaceMathematicalCharacters
	)(size)
}
```

## Wednesday (November 6th)
This day I went further down the rabbit hole with parsing the size. Luckily I had the format function which I only had to chain functions into. Eventually I moved the format function into its own module since I had been re-using it even inside the `format-length-for-result` module. In the end the format function looked like this:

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

Using functional programming principles makes the code much easier to read, you can just read "format: text to lower case, replace unknown size etc.". Also, when I want to parse it even further I only have to write a function that does that specific parsing and add it to the `format` arguments.