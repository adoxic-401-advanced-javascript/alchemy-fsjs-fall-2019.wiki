Shallow testing seems to be for testing components in isolation.  There are options for passing in props to simulate the interconnected information.  This seems like the basic step that you take before testing that everything works together.

Static rendering builds a test version of the react tree and then reads and traverses it using Cheerio. This allows you to test out the whole build to look for problems stemming from interconnections. 

Full rendering this is the most complete version because it just runs the code connected to a browser type environment. This testing is necessary for testing interaction between the code you write and the browser itself and other DOM information. 
