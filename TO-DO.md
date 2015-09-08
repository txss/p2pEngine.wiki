


### Improve GUI. 

Move to a standard HTML5/CSS3/JS, such as Bootstrap. 

- Read first three pages of getbootstrap.com. Run through examples.

- Translate pages after pages of SXP. 

- Make sure it is all factorized.

Study general ergonomy. 

Use class reflexion instead of the large switch in the JS view component. Same on Java view?

### Implement advanced search and more flexible search.

There is already a wikipage explaining what we want.

Parsing could be done with JavaCC.

First understand the principles of searching for an advertisement in JXTA.

Look at package scr/main/java/model/network/search. This is the current search. Now, in the subfolder extended you find classes to make union of results, etc.

You need to be able to parse a search expression into a tree of such classes. You could use JavaCC and JJTree for that. 

### Port to Android.

3 Options.

All in JS Solution? (Look at Kademlia for P2P via Websockets, Angular JS...)

Make the Java backend Android compatible? (Look at Peerdroid for P2P, Multiplatform frameworks for Java...)

Move app onto server, and make frontend accessible, after authentication, by a standalone Android app which just opens it in a browser (hiding the browser).

### Add a trust system.

Once a contract is signed, you get to evaluate the parties. 

Make sure this is authentified: no one can just generate good/bad comments.

### Code improvements

Application components having a pointer to Application.

Lost connection popup.

### Features

Ban an illegal content that you may host locally for resilience.

Ways to authentify physical people with their keys? Certification Agencies?

Legal aspects.


### Bugs

Being able to favourite other user object.

Able to use a known user's key (Input format).

Complete contract signature.

Check uncontrolled resilience overnight.


