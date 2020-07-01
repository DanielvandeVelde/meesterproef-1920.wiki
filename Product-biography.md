# Product biography

This is my product biography with some things I did.  
A lot more happened, but I can't write down everything that happened in a 5 week period or this would be huge.  
There's a more [group focused product biography here](https://github.com/aaraar/strvct/wiki/Product-Biography) and I have a [self reflection over here](https://github.com/DanielvandeVelde/meesterproef-1920/wiki/Reflection)

## Week 1

Working out a couple of the needed functions by sketching them.  
It's easier to work from a visual standpoint especially when working in a group.  
If aspects of my drawing(s) are bad, we can find out why and create something good! :-) 

I talked with Vasilis about how to design without a specific user since this project is kind of a b2b solution.   
He told me that even though the user isn't well defined, it's still a person that you can design for.    
So I kept having the person in mind instead of the 'office worker'  or 'business' while designing the functions.  

Also set up a [debriefing](https://github.com/DanielvandeVelde/meesterproef-1920/wiki/Debriefing) and did some [research](https://github.com/DanielvandeVelde/meesterproef-1920/wiki/research).

<details>
<summary> First attempt at working out a few of the functions </summary>

### Start screens

<kbd>![Start screen](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/start1.jpg "Start screen")</kbd>

Possible first start screen.   
**1** will be the place to either have a little explanation of what Strvct is/does and what to expect of the journey in the application itself.   
If users are more tech-savy there could also be a changelog here informing them of the new features.  
**2** will be either an upload/create new button or will combine this functionality into one button.  
The upload button will let the user either drag a file or paste text into a textarea.   
**3** will have the user continue with the structured vocabulary they started earlier/already finished earlier.  
It's always nice to be able to come back and not finish everything in one go, especially with something as complex as this.  

<kbd>![Upload screen](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/start2.jpg "Upload screen")</kbd>

Example of a possible upload screen.     
Keeping it simple by letting a user paste the information/data or browse through their files to find a file to upload.  
When user is dragging a file into the screen this will move to a design pattern for dropping a file into the uploader:

<kbd>![Filedrop screen](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/start3.jpg "Filedrop screen")</kbd>

### Visualisations

<kbd>![Forcegraph](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/visual1.jpg "Forcegraph")</kbd>

Forcegraph will show the relation of the different items with arrows.   
**1** There's a possibility that these arrows can go from only one side to another, but I still need to research that. 
(ex: Someone1 knows Someone2 but Someone2 is unaware of Someone1)  
**2** Only when hovering over will it show the name of the node as well as the names of the arrows/relationships it has.  
This will make navigating a lot cleaner and if someone is experienced with the data they will have no problem finding the right part of the visualisation.

<kbd>![Labels](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/visual2.jpg "Labels")</kbd>

**1** This will be a more hierarchical view of the data that will work better on smaller datasets.  
All the nodenames will be shown as well as the name of the relationships between these nodes.  
**2** This will be a draggable canvas so everything will be viewable but no text or nodes will be too small to be readable. Stuff can overflow to the sides.  

### Triples

<kbd>![Triple editor](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/triple1.jpg "Triple editor")</kbd>

Basic overview for an editor. With a searchbar that can search through anything matching the query wether it's in subject, predicates or objects. Alphabetizing and sorting A-Z from subject will lead to a proper structure and display of the information.
**1** Table header - showing the triples in three columns for the subject, predicates and the object.  
**2** Actual data - subject, the predicates (probably formatted in camelCase) and object.  
**3**When hovering over gives the option to edit (probably a small pencil or a different design pattern) when clicked will give an inputfield to edit the information.  Also able to delete an entire row from here.  
Deleting the entire row will probably need a pop-up to confirm so it doesn't get pressed accidentally. 
Editing the object/subject will probably update other object/subjects as well if intergration is set-up that way.  
**4** Creating a new row of triples.

<kbd>![Advanced editor](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/triple2.jpg "Advanced editor")</kbd>

**1** More advanced style editor by adding objects and the related subjects in a more oldschool tree view.  When clicked will change the triple editor in the main-view to filter out just that single object and its triples.    
**2** Predicates might just be able to be implicit here, will give an hierarchical overview of the objects of the selected subject.    
**3** Will still be the triples editor shown earlier.    

<kbd>![Triple tree](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/tree1.jpg "Triple tree")</kbd>

More detailed view of the hierarchical tree.    
Subjects on one hand, objects visible under it.   
Able to expand or minimize the subject to show other objects.   
These objects are subjects themselves for other triples (probably) and will then be able to show different objects under them.   

</details>

## Week 2

Working hard on creating different prototypes.     
I used several of my sketches that had basic functionalities to expand upon those and prototype different screens with varying degrees of style, ui and functionality.   
Also my first tries at visualising actual .ttl data.   

I talked with Joost about how to efficiently store data to use in multiple functions since the dataset we use are so large.   
Joost came up with a solution to use GraphQL and query our own API for more specific results.   
I might implement that but for now I will focus on creating the prototypes and solving the case.    

With Koop I discussed having 1 primary action per screen to simplify this difficult case for users who might be unfamiliar with Structured Vocabularies or any of the technical aspects.  
Koop had the wisdom to tell me that even though one primary action per screen is great, it doesn't mean that there are no other actions on screen.   
Which is... the truth.. I focussed on having 1 primary action on a screen and some secondary actions as well where they were needed.  
Some of the stuff that is there for usability such as design or colors I hid behind a single-click option, to still have a concrete division between the important and the less important bits of the application.  

<details>
<summary> The week of prototypes! </summary>

### Start

<kbd>![Start prototype](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/start.png "Start prototype")</kbd>

[Demo for this screen can be found here](https://danielvandevelde.github.io/meesterproef-1920/demos/start.html)   
First attempt at picking a bit of look/feel and colors.  
Figuring out a logo, UI, colors and making something that looks corporate, interesting and like a proper start screen.  
Maybe a bit boring, that's why I spiced things up for the Upload screen.

### Upload 

<kbd>![Upload prototype](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/upload.png "Upload prototype")</kbd>

[Demo for this screen can be found here](https://danielvandevelde.github.io/meesterproef-1920/demos/upload.html)   
Making something that looks a bit interesting for the upload screen.  
Again working with a bit of a darker color for the background and a edged look for the window.  
Big drop zone for any files or a button with the browser-setting language for the upload.  

### Triples + Visualisation

<kbd>![Triples+Vis prototype](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/vis1.png "Triples+Vis prototype")</kbd>

[Demo for this screen can be found here](https://danielvandevelde.github.io/meesterproef-1920/demos/visualisation1.html#content)   
Attempt at making a screen that shows the visualisation and a way to edit triples.  
Triples on the left can be edited and a title can be given to the structured vocabulary.
Currently just for look and feel to get feedback and I think it's a little too much functionality in one screen.  
Especially with the tab for the 'design' of the visualisation, that's a good idea but weird to have hidden when so much is already being shown.  
The data here is fake static data and the visualisation is just a random D3 thing I found somewhere I could use for this prototype.

### Visualisation + visual editor

<kbd>![Visualisation editor prototype](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/vis2.png "Visualisation editor prototype")</kbd>

[Demo for this screen can be found here](https://danielvandevelde.github.io/meesterproef-1920/demos/visualisation2.html)   
Probably one of the coolest so far.  
A way to create different SVG circles with text and draw an arrow around.  
Pretty basic stuff but it will probably really work for small scale structured vocabularies.  
It's also an interesting way to go about creating one.  
Will probably not be implemented because of how difficult it would be to create this myself.

### Triples

<kbd>![Triples editor prototype](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/triples.png "Triples editor prototype")</kbd>

[Demo for this screen can be found here](https://danielvandevelde.github.io/meesterproef-1920/demos/triples.html)   
I think this is another pretty good concept since it has a bunch of functionalities that I think are well thought out.  
There's a way to see, edit and add different triples.  
There's a way to order those triples (A-Z or Z-A) as well as search over the whole or in specific objects, predicates or subjects.  
This doesn't have a back-end yet, but as a proof of concept might be one of the ones I will eventually go with since it seems the easiest to work with to me.  
Look and feel is heavily inspired by Microsoft Office application like Excel.   
This is on purpose to give it a bit of a corporate feel and to not confuse users by introducing new patterns or a scary 'new' looking interface.

### TTL to JSON

<kbd>![TTL to JSON prototype](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/ttltojson.png "TTL to JSON prototype")</kbd>

[Demo for this screen can be found here](https://danielvandevelde.github.io/meesterproef-1920/demos/ttltojson.html)   
Of course I also had to make a start with the data and not just design a bunch of cool stuff. 
This is just a single way of visualising, prototyping visualisations and such will be what I do in the next week, this is mostly parsing the data and making sure I can make something meaningful.  
Wallscope gave us three different examples to use and I tried my best to create a nice visualisation with these.  
I found [a parser](https://github.com/frogcat/ttl2jsonld) that works client-side as well as on node to parse .TTL files to JSON-LD. So I've been using that to relieve myself from some annoyance.  

Here's the to-do for this stage of prototyping:

- [x] Grabbing the .ttl file with fetch
- [x] Putting it through the [ttl2jsonld](https://github.com/frogcat/ttl2jsonld) parsing to get a somewhat decent JSON-LD file
- [x] Getting the data out of it that I most likely need
- [x] Stripping broader of the link and naming it like the ID of the parent node
- [x] Put it in a format to create graphs
- [x] Check which concepts have parents to create links between them
- [x] Big dataset has several items as arrays, not strings. Grab the best one or all of them for parent-child links.
- [x] Grab only the English items out of certain arrays.
- [ ] Remove hard coding so it works with every dataset ever, maybe let a user select which labels are important? (if thats even needed)
- [x] Fixed declaration of .BBox() so it doesnt crash on Firefox
- [x] Use the given notes in the .ttl as extra info when hovering a node(only available in small dataset)

Fun picture of me trying to parse a large dataset which completely failed:

<kbd>![failed large data prototype](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/large%20data.png "failed  large data prototype")</kbd>

And the proper view once it did work: 

<kbd>![large dataset prototype](https://raw.githubusercontent.com/DanielvandeVelde/meesterproef-1920/master/wiki/large%20dataset.png "large dataset prototype")</kbd>

</details>

## Week 3

In week 3 I focussed on the actual data from the API and how to manipulate this.   
Of course I already had a small set-up from the prototypes but having the actual dynamic data was a big leap.   
This also meant I could start working on my actual data-visualisation.

Most of this week was also spend discussing certain parts with the other students in my group, discussing which of my sketches and prototypes we were going to use and if they themselves had any ideas on what we could do.   
This was a vital time in our process since we finally had a good idea on what the case was, what we could do and how we could do it and actually start work on the project.  

With Vasilis I talked about when something becomes 'too much' and when something you have made is finished.  
In the design department it felt like adding more functionalities would make everything look cluttered.  
As well as the feeling that adding anything more than just fulfilling the primary needs of the users would get into a niche and edge-cases.   

I also discussed Progressive Enhancement with Janno, since that was something we all would have liked to see in the application.   
It turned out that he also thought it was basically impossible to create static pages for every single part of the dataset to make them accessible even without Javascript.   


<details>
<summary>
Small bits on what I did week 3
</summary>
  
I did some basic styling of what the page would look like, very very basic styling.    

I worked together with Bas to create a treeview.   
He then worked on the treeview more to make sure there was a some styling added to it and it actually looked decent.   
Then I continued working on getting the data from the clicked item in the treeview and create a sunburst visualisation with that.   

A lot this week was spend on figuring out Bas' Git Workflow which really worked well once I got used to it.     

</details>

## Week 4

The week of multiple visualisations.  

<details>
<summary>
Visualisations and small features
</summary>

Worked on expanding the sunburst this week and creating it so it would work with the data from the treeview as well as normally.    
I created a packed circle as well, which was probably one of the easier ones to create since the data can stay hierarchical just like the sunburst.         
Next to that I created a force graph which was the most annoying since it involved a lot of data manipulation. 

Note: pictures are newer than this week so there's a bunch of functionalities in them that really haven't yet happened.    
Woah, time travel.   

<kbd>![Sunburst](https://i.imgur.com/RuXjt2g.jpg "Sunburst")</kbd>  
 
<kbd>![Packed circle](https://i.imgur.com/6tmuP3J.jpg "Packed circle")</kbd>  
 
<kbd>![Force graph](https://i.imgur.com/C00BC3r.jpg "Force graph")</kbd>  

I also created a switch that would change the visualisation into the desired one.  
To do this I added a data-attribute to the element with the visualisation class.  
When one of the radio-buttons gets checked by clicking on the labels the data-attribute will be used to change the visualisation into the desired one.  

#### Small features (read: bugs)

I fixed the partitions of the sunburst.   
Apparently they get their size because of a weight you give the lowest child in the dataset.  
It will share the weight with its parent (and that ones parent etc.) so these parents themselves need to have empty values or they will only show up halve the size they actually are.   
This was annoying, but eventually I was able to fix it.   

For the forcegraph I needed to strip the dataset from it's hierarchical view.  
Since a force graph is only semi-hierarchical and can make connections between many different nodes instead of just a single one each time.  
This took some time to figure out but eventually I decided to map over the data again and create a new array.  
Bas helped me with writing this function into a promise since this function was async and didn't always give the proper results the way I wrote it:

```js

function flatten(node) {
    return new Promise((resolve, reject) => {
      let flatArray = [];
      flatArray.push({ //Pushing the node into the array
        name: data.name,
        id: data.id,
        parent: data.parent,
        group: 0
      });
      recursiveFlatten(node);
      function recursiveFlatten(node) {
        node.children.map(item => {
          if (item.children) {
            recursiveFlatten(item); //Run the function again but on the children of the node
            delete item["children"]; //Delete the children to keep the dataset small(er)
            flatArray.push(item); //Push the children into the array
          } else {
            flatArray.push(item); //If there are no children, just push them in the array and resolve
            resolve(flatArray);
          }
        });
      }
    });
  }
```
  

</details>

## Week 5

Week 5 was a week in which I felt like the main features were done and I could focus on some small but very important things.   

<details>
<summary>
Small, but important!
</summary>


After some discussion within the team we decided we needed to have a proper design instead of the ugly looking one I made while just testing and developing.  
Us being the code focussed developers we are, we of course left this until the very end.  
I moved some stuff around and went for a more Material design looking approach.  
The buttons are nicely rounded and feel good when clicked.   
I'm not ashamed I actually read back my notes from Sanne's presentation about (micro-)interactions from the pre-corona days when you met up and saw people in real life.  

Something that I thought was really easy ended up taking almost a day.  
The hover-states in the tree-view were supposed to be an easy thing to make, just a background-color and that's it!  
It turns out that because it were `<text>` items it wasn't that easy at all.  
So instead I had to draw a rectangle behind the text that would move wherever text was hovered as well as when it was clicked one would plant itself there and stay there.   

I also designed a small modified & add functionality to add and edit items from the dataset.  
This was a small functionality that we saved for last since Wallscope said they didn't find it that important and would rather see how we would tackle the big visualisations.   
Eventually we decided it would be worth putting it in, even if it was far from perfect.   

<kbd>![Edit](https://i.imgur.com/mjEOu0T.jpg "Edit")</kbd>

I also added focussed more on adding user-friendly things like a zero-state, loading state and error-states.  
Especially focussing on the error-states in giving good feedback to the user and telling them what happened, why, and how they could make sure they wouldn't see the error.

<kbd>![Zero state](https://i.imgur.com/Tl0oINn.jpg "Zero state")</kbd>

</details>