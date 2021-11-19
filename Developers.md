Welcome to the toolkit wiki!

The Kenna toolkit is a consolidated toolkit of functions for security professionals using Kenna and intended to be run in a docker container in production. During development, however, most developers prefer to set up an environment on their local system. 

# Getting the code and dependencies

 1) you should have a ruby setup, preferably set up with rbenv. The current Ruby version used by the connector is 2.6.
 2) in the toolkit directory, install bundler using the command `gem install bundler`
 3) install the dependencies using bundler `bundle install` 

# First steps 

A good place to start with development on the toolkit is by looking at the example task. Two methods matter: 
 - `self.metadata`: a method on the Task class, which self-describes how the task can be used, and what options it takes
 - `run`: the method that operates on the data it's passed.  

One easy thing to do for new developers is to copy the tasks/example folder to a new folder and adjust the name of the folder and the task (which should always match) to something like 'hello'. This creates a new task that is automatically available in the toolkit and can be called simply by running (in the root)
`bundle exec ruby ./toolkit.rb task=hello`

 