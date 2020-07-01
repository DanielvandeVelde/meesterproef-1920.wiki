# Reflection

This is a bit about how everything went.  
The work that I/we created and the process.   

## Self reflection

I learned quite a lot these past few weeks.  
From who Wallscope are and what they do with Structured Vocabularies and their big data.  
To actually understanding what a Structured Vocabulary actually is.  
I also learned some Pug and did a deep dive into D3, while manipulating the API data all over the place.  
I did some more stuff with SVG to create hover and focus states using Javascript.  
The coolest part was working in a team with an actual Git workflow.  
I was scared to do anything at first since it was my first time working in a repo that wasn't just for me.  
Creating branches, checkout and all that was completely new to me and was very interesting to learn.  
In the end I think I and we did well, I would've loved to completely finish everything and having the time to polish some functions that I think are a bit.. inefficient.  

## Group

The teamwork went rough at first but as soon as we got things going we were doing well.   
At first we had to do a lot of research to really understand what we were supposed to make, what the data meant we were working with and basically get an understanding of the case.   
This research part went really well but just took a long time to really understand.  
The sketching and prototyping went okay, but I realised the rest of the team was still in the earlier phases.  
This meant we really needed to set up some rules and make sure we could move forward with the project.  
I moved on to creating a client-side version of the application just to make sure the basis of the application stayed solid while we worked everything out.   
Eventually we had a sick workflow that was very cool (but scary) to use and reviewing pull requests and all the other group work felt very natural at the end.  
Definitely something that was new to me and cool to learn how to use, because Git can be a bit scary sometimes.   

## Grading

During the project we tried to split up the tasks as well as we could.   
This meant that after I created some of the sketches and prototypes I would continue creating the application mostly client-sided.   
Bas took the responsibility of setting up the server-side of things.  
This meant that for the grading rubric I had to focus on WAFS and couldn't take any of the PWA since that was Bas' territory.  
We didn't have a lot of browser tech solutions since progressive enhancement with a thing like this is almost impossible (See conversation with Janno in my product biography)   
Robert focussed took most of the browser-technologies rubric.  
We didn't do anything having to do real-time so using that rubric felt a bit useles as well.   
Eventually I took up the design as well and spend a lot of time with getting the svg's right but I don't

## Possible grading rubric

Since I've been working a lot on starting up the project itself, manipulating data and zooming on on that data by giving a detailed view I thought the rubric from WAFS would be one of the ways I could be graded for this case.   
Of course there are many other ways I/we could be graded and there's a lot of other things that are great in the application that don't really fit in any of the rubrics    

### Web App From Scratch

- [x] **Clean looking code with the correct syntax**    
     I never realised how hard it was to code in a team.  
     The code-styles were very different and we had to set up certain rules on how we would format our code to make sure everything was the same all around the board.  
     I think we ran into some problems but found the right solutions and we have some decent and clean-looking code now, although I'm sure if I go through it again I can find some mistakes :-)   

- [x] **Correctly scoped code divided in modules**   
      I moved the code into modules which Bas expanded upon even more since it was easier for the performance of the server.   
     We have everything correctly scoped and I think I put functions into functions even more than I usually do, not quite sure why but it felt a lot cleaner especially with something that was growing bigger every single week that we added something.  

- [x] **Async API request**   
     A little obvious to have API request, but it is what we need.  
     I added API request to post/get the data that we needed.  
     Bas expanded onto this by also asking Wallscope for different routes and eventually added more API requests such as a check if the dataset got modified and in the last week we added a route to add and edit new items to the dataset in the API database.  

- [x] **Manipulating data using map, filter and/or reduce**   
     There's tons of data manipulations going on.   
     Not only does the data get sanitized into something we can use more easily but it also gets transformed for every single visualisation like the treeview, sunburst and forcegraph. 

- [x] **Rendering JSON to HTML (D3/Pug)**    
     Using Pug as a templating engine and then using D3 to add the visualisations.   
     Pug was cool to learn and use, I have a better understanding of d3 and svg's but I feel like there's infinite things to learn about it.  

- [x] **Routing & states**    
      Routing can be very basic, states can be very tricky. It's important for the user feedback and perhaps the routes can play a role in the story of the application.  
      Eventually we added proper routes and in the last week I added several more explanatory error states as well.    
     Loading states was in there since almost the start.   
     Zero states (as well as explanatory error states) are in there as well and they feel natural, not like you need to read a book or a tutorial to get through the application.   

- [x] **Interface gives the user feedback**     
      User feedback is very important. But more than just :hovers, this ties in with states as well.   
      This took a while in the end to add hover states inside of the SVG that felt natural with the material design look of the whole application.  
      I think this worked out pretty well and it was a cool solution and addition to the whole thing.  

### CSS To The Rescue

- [x] Student understands the broader scope of CSS
      I do, I love working with CSS and even learning a bit of SASS while we were making this, but even though it's sufficient I'm not sure if it's done well enough to be graded on.

- [x] The student understands the progressive enhancement parts of CSS
      Our CSS is pure progressive enhancement and just increases the readability and viewing pleasure of the user by creating a pleasant environment to put the SVG's in and then creating interactivity with hover and click states by using checkboxes and the like.

## Improvements

After finishing a project I immediately feel like there are a lot of things I could've done differently.   
It was probably better to just create a persona and a userscenario, even thought I felt like I had a clear picture of who the user was since it was b2b.  
I also feel like I could've experimented more with the design in the end phases instead of only doing design iterations during the concepting stage.  
Technically I've learned a lot about git, Pug and Sass so I'm happy with that but will need to do a deep dive.  
I think it would've been smart to use a CSS strategy like BEM.  
I'm proud of what the interaction looks like and I feel like it's a lot more personal because of it, although the stuff we added in the last week like the add and edit as well as the a11y options definitely need an overhaul.  