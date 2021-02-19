# Welcome to my project!
This project was developed during my studies at the Otto-von-Guericke University in Magdeburg, Germany. 

The project is implemented using Angular, Typescript, and Solr. 

Solr is used as API to provide the data displayed in the Angular project. 

The data uploaded into Solr was extracted by a python script from Wikipedia Dump. It contains images, text files. 

The project preview once the Solr server is started and the Angular project is run is the following: 

![preview](https://github.com/anispahieva/search-engine/blob/main/screenshot.jpeg)

## How it works: 
The data is received by the Angular app in a JSON format which is then translated and worked upon to display the content of each object (query result). The user can mark topics as interesting which augments their rank and makes them appear higher in the search result. 