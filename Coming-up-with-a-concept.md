I want to let users know what the size of the museum objects are per century. I think that this will give interesting insights to users and the museum. I can also make this very explorative by adding interaction at frontend-data. This is how the concept will look like:

![Image of concept]()

## Refactoring the concept
Since my first concept was very vague and even I didn't really know what to do with it, I decided that it would be good to iterate and come up with another concept based on the data I had, which looked something like the following:

![Image of first iteration]()

## Refactoring the concept, again
When I figured out how the distribution of data was per century I also had to kill the above concept because a network chart wouldn't be the best visualization for the data. I therefore chose to use a simple barchart where the amount of results can go in per century. Also, I could then show the cultural categories with the highest average length that indicate how prosperous the culture was in that century. (I obviously wanted to calculate the oppervlakte but the db didn't allow me to). The concept now looks like this:

![Image of project](assets/home-page2.png)
![Image of project](assets/home-page.png)

Eventually, when we add interaction, it is possible for the user to click on a bar in the barchart, the results of the bubble chart will then update. It also works the other way around, if the user clicks on a bubble in the bubble chart, the barchart updates with the values in that category, sorted by century.