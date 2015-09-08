


### Improve GUI. 

Move to a standard HTML5/CSS3/JS, such as Bootstrap. 

- Read first three pages of getbootstrap.com. Run through examples.

- Translate pages after pages of SXP. 

Study general ergonomy. 

### Implement advanced search and more flexible search.

There is already a wikipage explaining what we want.

Parsing could be done with JavaCC.

First understand the principles of searching for an advertisement in JXTA.

Look at package scr/main/java/model/network/search. This is the current search. Now, in the subfolder extended you find classes to make union of results, etc.

You need to be able to parse a search expression into a tree of such classes. You could use JavaCC and JJTree for that. 

