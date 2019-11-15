## Things I altered for every chart
> You can see a dump of original and new at the bottom of this file

1. Use my own data, if the max on the example was amount for example I had to use results.length or something to make it work.
2. Make it (more) functional: if it wasn't functional already I divided the code into readable functions.
3. Use ES6 template strings instead of ES5 concatenation.
4. Alter function and variable names to something I understood or thought would be a better name
5. Only import the necessary d3 methods

## Building the bar chart
I used a template from Martijn since he already built a bar chart and that was really what I needed. He also wrote it functional so that gave me a good starting point from where I could build my horizontal bar chart. In the end I decided to strip the grid from the original Martijn's bar chart since it didn't look nice in my design. You can see my whole process below:

### Put arbitrary numbers into variables
I don't like arbitrary numbers in my code and reading the code of Martijn I came across quite a lot, I therefore decided that it would be better to put arbitrary numbers into super specific variables if needed:

```js
// Original code
// ...
const addLabelsToBarChart = (svg, categories, labelWidth, barSpacing) => {
  svg
    .selectAll("text")
    .data(categories)
    .enter()
    .append("text")
    .text(d => capitalize(d.name))
    .attr("x", (d, i) => 0)
    .attr("y", (d, i) => (i * barSpacing) + 10)
    .attr("class", "label")
    .attr("dy", 0)
    .attr("text-anchor", "end")
    .attr("transform", "translate(90," + 0 + ")")
    .call(wrap, labelWidth);
}
// ...

// My code
// ...
function addLabelsToBars(data, svg) {
	const extraSpacingToCenterLabels = 10
	const barSpacing = 30

	return svg.selectAll('text') // Select all later appended text elements
		.data(data) // Bind data to the text elements
		.enter()
		.append('text') // append the text elements to the svg parent
		.text((d) => d.century) // Make text equal to century of obj in arr
		.attr('x', 0) // Set x value to 0 so it aligns left
		.attr('y', (d, i) => (i * barSpacing) + extraSpacingToCenterLabels) // Set y value to same as bars but with some extra spacing to center the labels together with the bars
		.attr('text-anchor', 'end') // Align text right
		.attr('transform', 'translate(90, 3)') // Correctly align text taking padding etc into account
		.attr('class', 'bar-chart__label') // Add a class to alter styling later
}
// ...
```

### Don't import the whole d3 library if not needed (yay bundle size)
Also, I saw that Martijn imports the whole d3 library at the top of the file while just using some functions. I decided to change that so I only import the methods that I use:

```js
// Original
import * as d3 from 'd3'

// My code
import { select, scaleLinear, axisBottom, max } from 'd3'
```

### Make every function return some value
Since functional programming is all about input, process, output I decided that every function should return some value:

```js
// Original code
// ...
const addXScaleBarChart = (width, barSpacing, categories) => {
  return d3
    .scaleLinear()
    .domain([0, d3.max(categories, d => d.value)])
    .range([barSpacing, width - barSpacing]);
}
// ...

// My code
// ...
function calculateXScale(data, padding, width) {
	return scaleLinear() // Scale the x axis linear to values
		.domain([0, max(data, d => d.results.length)]) // Take the domain, starting with 0 and take the max datapoint as end
		.range([padding, width - padding]) // Use the padding as starting point for the range width of the x-axis and take the max width as end - padding
		.nice() // Add 0 and 800 to x-axis
}
// ...
```

## Building the bubble chart
I got the link to the example for the bubble chart from Marc. Although the example was not built very functional, it gave me a good starting point from where I could build out the bubble chart according to my liking. Also I had to rewrite it to something functional. I did it as follows:

### Remove color scheme
The example uses a color scheme because every color represents a specific category, I don't need that in my visualization so I deleted using the color scheme and just gave the circles a standard fill using css:
```js
// Original code
var color = d3.scaleOrdinal(d3.schemeCategory20);

// ...
.style("fill", function(d,i) {
  return color(i);
});

// My code
.attr('class', 'bubble-chart__bubble-circle')
```

```css
.bubble-chart__bubble-circle {
	fill: #fbc02d;
}
```

### Make everything functional
Since I want to write functional code I decided to break the example into different descriptive functions that I could use in the `createBubbleChart` function:

```js
// Original code
var node = svg.selectAll(".node")
  .data(bubble(nodes).descendants())
  .enter()
  .filter(function(d){
    return  !d.children
  })
  .append("g")
  .attr("class", "node")
  .attr("transform", function(d) {
    return "translate(" + d.x + "," + d.y + ")";
  });

node.append("circle")
  .attr("r", function(d) {
    return d.r;
  })
  .style("fill", function(d,i) {
    return color(i);
  });

// etc

// My code
const bubble = createBubble(svg, hierarchy, boundaries)
createBubbleContents(bubble)

function createBubble(svg, hierarchy, boundaries) {
  return svg.selectAll('.bubble')
    .data(boundaries(hierarchy).descendants()) // Add individual data to every circle using hierarchy for the diameter of every circle and use the total boundary to fit all circles in
    .enter()
    .filter((d) => !d.children) // Filter out everything that doesn't have a value for children
    .append('g') // Append the circle to the svg
    .attr('class', 'bubble-chart__bubble') // Add a class
    .attr('transform', (d) => `translate(${d.x}, ${d.y})`) // Position it correctly using transform-translate
}

function createBubbleContents(bubble) {
  bubble.append('circle') // Add a circle to the g of bubble
    .attr('r', (d) => d.r) // Set the radius to the radius that every bubble needs to have according to hierarchy
    .attr('class', 'bubble-chart__bubble-circle') // Add class for later styling

  bubble.append('text') // Add text to bubble
    .attr('dy', '.2em') // Set dy to .2em from center
    .style('text-anchor', 'middle') // Centrally align text
    .text((d) => d.data.key.substring(0, d.r / 3)) // Do things
    .attr('font-size', (d) => d.r / 4) // Set font size to a quarter of whatever the radius is
    .attr('class', 'bubble__text') // Add class

  bubble.append('text') // Append text
    .attr('dy', '2em') // Make it vertically align under above text
    .style('text-anchor', 'middle') // Centrally align text
    .text((d) => d.data.average) // Set contents to the average, could add cm here
    .attr('class', 'bubble__text') // Add class
}
```

## Transforming data
Chazz explained to me how the nest function of d3 worked. So he just helped me to get an understanding of nest. I then used nest and the ascending method to transform my formatted object into something that would be usable for the bubble chart:

```js
export default function(results) {
	// Thanks to Chazz for this
	const newData = nest()
		.key(result => result.category) // Results are my own
		.entries(results)
        
        // My own code
	const dataWithAverage = newData
		.map(item => ({
			...item,
			average: formatAverageLength(item.values)
		}))
		.sort((a, b) => descending(a.average, b.average))
		.slice(0, 5)

	return {
		children: dataWithAverage // according to the bubble chart example, it needed a children key
	}
}

function formatAverageLength(results) {
	const sum = results.reduce((total, result) => {
		return total + result.size
	}, 0)

	return sum / results.length
}
```
> I know I can just write code inside `sort` to sort something ascending or descending but I wanted to know how d3 handled that so therefore I decided I would use the ascending and descending modules of d3 instead of writing something myself. This way I don't have to re-invent the wheel.

Also I had to transform my object to be usable in the bar chart, I again used the descending function since I wanted to sort the centuries descending did that as follows:

```js
import { descending } from 'd3'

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
```

## Code before and after dump
### Bar chart code before
```js
import * as d3 from "d3";
import { wrap, capitalize } from "./helpers";

export default function renderBarChart(categories, width, height) {
  const barheight = 15;
  const barSpacing = 50;
  const labelWidth = 100;

  const svg = addGlobalSVGBarChart(width, height);
  const xScale = addXScaleBarChart(width, barSpacing, categories);
  addLabelsToBarChart(svg, categories, labelWidth, barSpacing);
  addXAxisToBarChart(svg, height, barSpacing, xScale);
  addGridlinesToBarChart(svg, width, height, xScale)
  addBarsToBarChart(xScale, svg, categories, barheight, barSpacing);
}

const addGlobalSVGBarChart = (width, height) => {
  return d3
    .select(".bar-chart")
    .append("svg")
    .attr("width", width)
    .attr("height", height);
}

const addBarsToBarChart = (xScale, svg, categories, barheight, barSpacing) => {
  svg
    .selectAll("rect")
    .data(categories)
    .enter()
    .append("rect")
    .attr("x", (d, i) => 100)
    .attr("y", (d, i) => i * barSpacing)
    .attr("width", d => xScale(d.value))
    .attr("height", barheight)
    .attr("class", "bar")
}

const addLabelsToBarChart = (svg, categories, labelWidth, barSpacing) => {
  svg
    .selectAll("text")
    .data(categories)
    .enter()
    .append("text")
    .text(d => capitalize(d.name))
    .attr("x", (d, i) => 0)
    .attr("y", (d, i) => (i * barSpacing) + 10)
    .attr("class", "label")
    .attr("dy", 0)
    .attr("text-anchor", "end")
    .attr("transform", "translate(90," + 0 + ")")
    .call(wrap, labelWidth);
}

const addXScaleBarChart = (width, barSpacing, categories) => {
  return d3
    .scaleLinear()
    .domain([0, d3.max(categories, d => d.value)])
    .range([barSpacing, width - barSpacing]);
}

const addXAxisToBarChart = (svg, height, barSpacing, xScale) => {
  const xAxis = d3.axisBottom(xScale).ticks(4);
  svg.append("g")
    .attr("transform", "translate(50," + (height - barSpacing) + ")")
    .attr("color", '#9AA1A9')
    .attr("class", "x-axis")
    .call(xAxis)
    .call(g => g.select(".domain").remove())
}

const addGridlinesToBarChart = (svg, width, height, xScale) => {
  const x = xScale;

  svg.append("g")
    .attr("class", "grid")
    .attr("transform", "translate(50," + (height - 45) + ")")
    .attr("stroke", "#E9EBF1")
    .call(makeXGridlines(x)
      .tickSize(-height)
      .tickFormat("")
    )
}

// https://bl.ocks.org/d3noob/c506ac45617cf9ed39337f99f8511218
const makeXGridlines = x => d3.axisBottom(x).ticks(4)
```

### Bar chart code after
```js
import { select, scaleLinear, axisBottom, max } from 'd3'

// Thanks to Martijn for providing a template
// https://github.com/MartijnKeesmaat/functional-programming/blob/master/src/scripts/renderBarChart.js

export default function(data, width = 800, height = 320) {
	const padding = 50
	const ticks = 6

	const svg = createChartBlock('.bar-chart', width, height)
	const scale = calculateXScale(data, padding, width)

	addLabelsToBars(data, svg)
	addHorizontalAxis(svg, scale, height, padding, ticks)
	addBars(data, svg, scale, padding)

	return svg
}

function createChartBlock(selector, width, height) {
	return select(selector)
		.append('svg')
		.attr('width', width)
		.attr('height', height)
}

function calculateXScale(data, padding, width) {
	return scaleLinear()
		.domain([0, max(data, d => d.results.length)])
		.range([padding, width - padding])
		.nice()
}

function addHorizontalAxis(svg, scale, height, padding, ticks) {
	const horizontalAxis = axisBottom(scale).ticks(ticks)

	return svg.append('g')
		.attr('transform', `translate(50, ${height - padding})`)
		.attr('class', 'bar-chart__x-axis')
		.call(horizontalAxis)
		.call(g => g.select('.domain').remove())
}

function addBars(data, svg, scale, padding) {
	const barHeight = 15
	const barSpacing = 30

	return svg.selectAll('rect')
		.data(data)
		.enter()
		.append('rect')
		.attr('x', padding * 2)
		.attr('y', (d, i) => i * barSpacing)
		.attr('width', (d) => scale(d.results.length - padding))
		.attr('height', barHeight)
		.attr('class', 'bar-chart__bar')
}

function addLabelsToBars(data, svg) {
	const extraSpacingToCenterLabels = 10
	const barSpacing = 30

	return svg.selectAll('text')
		.data(data)
		.enter()
		.append('text')
		.text((d) => d.century)
		.attr('x', 0)
		.attr('y', (d, i) => (i * barSpacing) + extraSpacingToCenterLabels)
		.attr('dy', 0)
		.attr('text-anchor', 'end')
		.attr('transform', 'translate(90, 3)')
		.attr('class', 'bar-chart__label')
}
```

### Bubble chart code before
```js
dataset = {
  "children": [{"Name":"Olives","Count":4319},
                {"Name":"Tea","Count":4159},
                {"Name":"Mashed Potatoes","Count":2583},
                {"Name":"Boiled Potatoes","Count":2074},
                {"Name":"Milk","Count":1894},
                {"Name":"Chicken Salad","Count":1809},
                {"Name":"Vanilla Ice Cream","Count":1713},
                {"Name":"Cocoa","Count":1636},
                {"Name":"Lettuce Salad","Count":1566},
                {"Name":"Lobster Salad","Count":1511},
                {"Name":"Chocolate","Count":1489},
                {"Name":"Apple Pie","Count":1487},
                {"Name":"Orange Juice","Count":1423},
                {"Name":"American Cheese","Count":1372},
                {"Name":"Green Peas","Count":1341},
                {"Name":"Assorted Cakes","Count":1331},
                {"Name":"French Fried Potatoes","Count":1328},
                {"Name":"Potato Salad","Count":1306},
                {"Name":"Baked Potatoes","Count":1293},
                {"Name":"Roquefort","Count":1273},
                {"Name":"Stewed Prunes","Count":1268}]
};

        var diameter = 600;
        var color = d3.scaleOrdinal(d3.schemeCategory20);

        var bubble = d3.pack(dataset)
            .size([diameter, diameter])
            .padding(1.5);

        var svg = d3.select("body")
            .append("svg")
            .attr("width", diameter)
            .attr("height", diameter)
            .attr("class", "bubble");

        var nodes = d3.hierarchy(dataset)
            .sum(function(d) { return d.Count; });

        var node = svg.selectAll(".node")
            .data(bubble(nodes).descendants())
            .enter()
            .filter(function(d){
                return  !d.children
            })
            .append("g")
            .attr("class", "node")
            .attr("transform", function(d) {
                return "translate(" + d.x + "," + d.y + ")";
            });

        node.append("title")
            .text(function(d) {
                return d.Name + ": " + d.Count;
            });

        node.append("circle")
            .attr("r", function(d) {
                return d.r;
            })
            .style("fill", function(d,i) {
                return color(i);
            });

        node.append("text")
            .attr("dy", ".2em")
            .style("text-anchor", "middle")
            .text(function(d) {
                return d.data.Name.substring(0, d.r / 3);
            })
            .attr("font-family", "sans-serif")
            .attr("font-size", function(d){
                return d.r/5;
            })
            .attr("fill", "white");

        node.append("text")
            .attr("dy", "1.3em")
            .style("text-anchor", "middle")
            .text(function(d) {
                return d.data.Count;
            })
            .attr("font-family",  "Gill Sans", "Gill Sans MT")
            .attr("font-size", function(d){
                return d.r/5;
            })
            .attr("fill", "white");

        d3.select(self.frameElement)
            .style("height", diameter + "px");

```

### Bubble chart code after
```js
import { pack, select, hierarchy } from 'd3'

// Props to Alok K. Shukla for writing the article and to Marc for providing the link
// source: https://bl.ocks.org/alokkshukla/3d6be4be0ef9f6977ec6718b2916d168
// And then written it cleaner and more functional

export default function(data, diameter = 600) {
	const boundaries = pack(data)
		.size([diameter, diameter])
		.padding(1.5)
	const svg = createChartBlock(diameter)
	const hierarchy = setHierarchy(data)
	const bubble = createBubble(svg, hierarchy, boundaries)

	createBubbleContents(bubble)
	setFrameHeight(diameter)

	return svg
}

function createChartBlock(diameter) {
	return select('.bubble-chart')
		.append('svg')
		.attr('width', diameter)
		.attr('height', diameter)
		.attr('class', 'bubble-chart__boundary')
}

function setHierarchy(data) {
	return hierarchy(data)
		.sum((d) => d.average)
}

function createBubble(svg, hierarchy, boundaries) {
	return svg.selectAll('.bubble')
		.data(boundaries(hierarchy).descendants())
		.enter()
		.filter((d) => !d.children)
		.append('g')
		.attr('class', 'bubble-chart__bubble')
		.attr('transform', (d) => `translate(${d.x}, ${d.y})`)
}

function createBubbleContents(bubble) {
	bubble.append('circle')
		.attr('r', (d) => d.r)
		.attr('class', 'bubble-chart__bubble-circle')

	bubble.append('text')
		.attr('dy', '.2em')
		.style('text-anchor', 'middle')
		.text((d) => d.data.key.substring(0, d.r / 3))
		.attr('font-size', (d) => d.r / 4)
		.attr('class', 'bubble__text')

	bubble.append('text')
		.attr('dy', '2em')
		.style('text-anchor', 'middle')
		.text((d) => d.data.average)
		.attr('class', 'bubble__text')
}

function setFrameHeight(diameter) {
	return select(self.frameElement)
		.style('height', `${diameter}px`)
}
```