***
# About
If you are reading this you are probably wondering how you can share your hard work with others through a www.myawesomeprojectname.com. You want people to go to your website, click a few buttons, enter numbers here and there, have your code written in Python, Matlab, R, or C++ do the number crunching in the back, and for a pretty graph to appear before your valued beta testers. However, when you google how to do this you are bombarded with all these options (Amazon Web Services, DigitalOcean, PythonAnywhere, Heroku, etc) that appear great but once you try them out you realize they are super complicated and that they have their limitations usually that you cannot run X program that you already coded up. This tutorial walks you through a simple way to get your project up and running for free in 3 steps:
1. Install Requirements
2. Setup Local Server
3. Expose Local Server

## Requirements
***
Let's go through an important question to see if this tutorial is right for your project:
* The project only uses Javascript and/or PHP?

If so things are a lot easier! You can use what people call "static pages" and host it for free on github pages. You can embed surveys and forms to collect user data, use their cameras, and create pretty graphs. There are many libraries available for Javascript that may do what you need so give it some thought before discarding it as an option. See these examples: 
* [Face Substitution w/ Camera](https://auduno.github.io/clmtrackr/examples/facesubstitution.html), [Code](https://github.com/auduno/clmtrackr)
* [Machine Learning Graphs](http://cs.stanford.edu/people/karpathy/convnetjs/demo/classify2d.html), [Code](https://github.com/karpathy/convnetjs/tree/master/demo)

***
For everyone else, we need to look at converting our machine into a webserver. This method is the quickest for those who:
* Don't expect too much traffic (<100 people at once)
* Are okay with their computer hosting the webserver (you can still use it like a normal computer)
* Understand that when the computer is down, the webserver is down
* It automatically takes your ip every few minutes so once it is setup it is automagic

You can do this in Windows, Mac, or Linux. The only requirement and arguable the most difficult part is that you need to have all of your code together working on one machine. A safe choice to accomplish this is to use Python since it is a very flexible language and contains bindings for most languages: R, C++, Java, Matlab, etc. So for example integrating Matlab into our webserver. A good option is to use Python Flask to act as the webserver and then use the Matlab Engine API for Python to communicate back and forth between Python and Matlab. 

### Installing Python


## Setup Local Server
Now that we have all of our project dependencies installed, we can simply integrate everything into our example using Python Flask