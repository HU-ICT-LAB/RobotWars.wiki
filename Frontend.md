Issues: [#16](../issues/#16), [#50](../issues/#50)

## What kind of technology are we going to use for the frontend? ##

We have looked at a few options.
* [OpenWC (Open Web Components)](https://open-wc.org/)
* Returning HTML/CSS/JS via the [flask api](https://github.com/HU-ICT-LAB/RobotWars/wiki/Server-and-its-requirements)
* [React](https://reactjs.org/)

### OpenWC ###
The first thing we noticed is that [their github page says ING used it](https://github.com/open-wc/open-wc), this instantly gives a good feeling about the technology ofcourse. OpenWC uses LitElement which our software developer has already used before so he will be able to pick it up rather easily. OpenWC works with components for all of the individual parts in the webapp. This is a "nice to have" since we can use components from other projects and we can reuse our own components. 

### Returning HTML/CSS/JS via the flask api ###
This will probably be the most effort since we have to do everything by hand. This will also give more coupling between our modules since everything happens on the api side. We already don't see why this is better than OpenWC so we stop researching this.

### React ###
React looks alot like OpenWC since it also is component-based. React is alot quicker to use than OpenWC since you don't need to need to use all of the lifecycles. This is automatically managed in React. Since our webapp will only be a small menu we don't need alot of complicated things. React can be used to quickly make a working product. Our software developer has also used this before.

### Our pick ###
Since React is the quickest in realising all of our needs and our software developer has the most experience with this technology, this will be our pick.

## The Webapp ##
We need a simple menu where we can control all of the api calls such as starting and stopping the robots.

### WireFrame ###
![Wireframe of the webapp](https://raw.githubusercontent.com/HU-ICT-LAB/RobotWars/main/wiki_pictures/WireFrame_WebApp.png)