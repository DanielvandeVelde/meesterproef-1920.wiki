# Concepts and prototypes

## Week 1

Working out a couple of the needed functions in sketch form.     
**Fact of the week**: Did you know that Firefox/GitHub does not support the EXIF-orientation tag so all my images are all rotated the wrong way on Firefox (and I need to fix that).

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

## Week #2


Working hard on creating different prototypes.  
I used several of my sketches that had basic functionalities to expand upon those and prototype different screens with varying degrees of style, ui and functionality.
Also my first tries at visualising actual .ttl data.

<details>
<summary> The week of prototypes! </summary>

### TTL to JSON

Of course I also had to make a start with the data.  
Wallscope gave us three different examples to use and I tried my best to create a nice visualisation with these.  
I found [a parser](https://github.com/frogcat/ttl2jsonld) that works client-side as well as on node to parse .TTL files to JSON-LD. So I've been using that to relieve myself from some annoyance.  

Here's the to-do:

- [x] Grabbing the .ttl file with fetch
- [x] Putting it through the [ttl2jsonld](https://github.com/frogcat/ttl2jsonld) parsing to get a somewhat decent JSON-LD file
- [x] Getting the data out of it that I most likely need
- [x] Stripping broader of the link and naming it like the ID of the parent node
- [x] Put it in a format to create graphs
- [x] Check which concepts have parents to create links between them
- [x] Big dataset has several items as arrays, not strings. Grab the best one or all of them for parent-child links.
- [x] Grab only the English items out of certain arrays.
- [ ] Work with every dataset ever, maybe let a user select which labels are important? (if thats even needed)
- [ ] Because of my use of BBox() the redrawing of the svg crashes it on Firefox... yeah..

</details>