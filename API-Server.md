After playing around and typescript it looks like the library for Lang chain that has written in typescript sucks or at least is not compatible with Vite. Which is all well and good because the artificial intelligence stuff probably never should have been part of the front and client anyways. So this week is the backend that manages the LangChain stuff needs to be in something other than Vite, and probably something other than typescript. And you know what that means. A data science application? Yeah it's gotta be python. 

As far as the server framework goes, [Flask](https://flask.palletsprojects.com/en/2.3.x/quickstart/#a-minimal-application) looks [easy as hell](https://auth0.com/blog/developing-restful-apis-with-python-and-flask/). I should be able to just wire up random rest and points to functions that call python code that I can copy from tutorials etc. I will simply build a corresponding typescript client interface to go along with the python API. Easy Peezy. 

Here's [another](https://flask.palletsprojects.com/en/2.3.x/tutorial/) Flask tutorial.

As for actually hosting this API server, I'm not sure. I feel like I don't wanna worry about it until I get there. I could put it on Heroku or I might be able to convert a python code into something that can run in AWS lambdas. IDK. Let's focus on getting it running locally first.

This [Zappa](https://github.com/zappa/Zappa) library looks badass. Makes deploying a Python server as an AWS Lambda super easy. Let's go with that.