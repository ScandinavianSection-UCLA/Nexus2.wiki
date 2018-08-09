# Index
* [Overview](How-Things-Work#overview)
 * [Objective](How-Things-Work#objective)
 * [Glossary](How-Things-Work#glossary)
* [Tab Viewer](How-Things-Work#tab-viewer)
# Overview
## Objective
The goal of this documentation is to provide detailed descriptions of how each major component is organized and functions. Readers should be able to use this to understand the logic flow and HTML structure of each component. 

## Glossary
### Component
A self-containing feature that largely functions independently of other features. Respect to this application, components will be self-contained to a specific directory in `src`. For instance, the mapping component that displays location pins and various map layers refers to the code found in `MapComponent` directory under `src`. 
### Artifact
An element of immutable data received by a component (i.e person, story, place). It is key that an artifact does not get altered within the component that receives it to ensure accurate display of historical information or technical rendering. For instance, a person JSON object containing `name`, `occupation`, `birthday`, etc. [insert example]
### Display Artifact
A type of artifact that will be displayed including persons, stories, and places.   

# Tab Viewer
## Description 
This component is the framework that provides the logic for tab actions (i.e. viewing, switching, adding, and deleting tabs). To improve efficiency, the logic used for these actions does not follow traditional tab component logic of working with entire instances of tabs. Instead, this component manipulates an array of tab artifacts. Each tab artifact contains tab specific information such as title of the tab, type of display artifact the tab should display, and the display artifact itself.  