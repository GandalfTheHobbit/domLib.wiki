# Documentation

### Basics
In this library, functions are accessed by doing d.[function name].

***
### getId
#### d.getId(id)
Used inplace of document.getElementById(id).

For example: d.getId("test") would get the id of "test", and is equivalent to document.getElementById("test").

You can directly use it, so you can do d.getId("test").innerHTML, and it will work fully.
***
### setTColour / setTColor (I will use the British spelling, you can use either)
#### d.setTColour(colour,id)
This sets the colour of the text in a specific id.

For example: d.setTColour("red","paragraph1") would set all of the text in the id "paragraph1" to red. It can also support other colour schemes, such as rgb and hexadecimal.
***