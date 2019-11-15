In the second week I started using d3 for the first time ever. In the beginning it was a lot to handle... I was very overwhelmed by the d3 syntax and the mindf*ck that I first had to select DOM elements before they were even added to the DOM itself. Just look at this:

```js
function addBars(data, svg, scale, padding) {
	const barHeight = 15

	return svg.selectAll('rect')
		.data(data)
		.enter()
		.append('rect')
		.attr('x', padding * 2)
		.attr('y', (d, i) => i * 30)
		.attr('width', (d) => scale(d.results.length - padding))
		.attr('height', barHeight)
		.attr('class', 'bar-chart__bar')
}
```

Isn't that mindblowing? To me it was. After a while I got used to it, but man, it was difficult to wrap my head around.

As stated in the readme, most of my d3 code comes from other sources than my own brain. Of course it would, otherwise I think I wouldn't be able to build a datavisualization like this in just 2 days.

When building the bubble chart, I got used to d3 and building functional patterns into the example code wasn't that much of a pain. 

Also, I find that d3 makes it very easy to transform your data in such a way that you can use it in your visualization:

```js
export default function(data) {
	return Object.entries(data)
		.map(([key, value]) => ({
			century: key,
			results: [...value.results, ...value.emptyResults]
		}))
		.sort((first, second) => {
			return descending(first.century, second.century)
		})
}

// AND

export default function(results) {
	// Chazz explained to me how nest works, I used this knowledge to implement it in my own code (using result.category as key and results as entries etc).
	const newData = nest()
		.key(result => result.category)
		.entries(results)
        
        // I then wrote this myself, specifically using the spread operator to add a copy of the original item and add an average to it.
	const dataWithAverage = newData
		.map(item => ({
			...item,
			average: formatAverageLength(item.values)
		}))
		.sort((a, b) => descending(a.average, b.average))
		.slice(0, 5)
        
        // According to the bubble chart example every object needed a children key where the data should be the value.
	return {
		children: dataWithAverage
	}
}
```

All in all I had a lot of fun using d3 and it can be used functional in a very easy way which in turn makes the d3 code pretty okay to follow. However, working with svg's in the browser is still a pain...