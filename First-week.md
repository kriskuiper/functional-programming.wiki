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

After I got my build figured out I started to visualize my concept. I think the visualization should show objects from small to big. Also it should point out the aggregate width of all boats or something. While scrolling down the background should be darkened because if it's bigger it will sink faster. This is what it would kind of look like:

![Add sketch]()