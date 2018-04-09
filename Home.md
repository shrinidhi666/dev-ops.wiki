# DEV-OPS is a simple tool inspired by salt-stack.
Like salt-stack this uses very basic subset of YAML to read and write state files.
This also has a per state events that can be fired on start,end and while returning results.
Master server is http based for simplicity and easy scaling using any of the webservers available ( like nginx ).

Python Libraries/Technologies used:
* Zero-MQ
* YAML
* Flask
* Jinja2


Features
* Run commands - Option to run in ordered sequence.
* Update text based files - Option to use jinja2 templating.
* Update files on systems.
* Easily Scalable using webservers.
* Event based system - options to fire start, end and result events and handle them accordingly using python scripting.








