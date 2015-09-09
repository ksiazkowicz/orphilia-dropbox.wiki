![logo](https://raw.githubusercontent.com/ksiazkowicz/orphilia-dropbox/master/branding/orphilia_new.png)

**Orphilia** is an open-source Dropbox client written in Python. Project's main goal is to provide an open-source desktop Dropbox client for platforms, that aren't supported (for example, Haiku). Orphilia is script-based which makes it platform-independent. It's written using Dropbox SDK from [here](https://www.dropbox.com/developers/reference/sdk), which has been integrated into Orphilia's source code and is not required for installation.


##Independent##

No matter what platform are you using (PowerPC, ARM or maybe x86) - Your computer would have no trouble with running Orphilia. It's script-based and doesn't require recompiling. 

##Open##

Orphilia is open-source, which means you can modify, fork, commit patches, improve and redistribute it without any copyright infringements until you follow the MIT license.

##Tips & Tricks##
###Limiting upload or download speed###
**Orphilia** uses max upload and download if you don't limit it. To limit the speed, use **trickle**: http://www.tuxradar.com/content/control-your-bandwidth-trickle

###I want to use my own Dropbox App keys
go to https://www.dropbox.com/developers/apps and create your own Dropbox app
then open the file orphiliaclient/client.py
and change these lines:

	APP_KEY = 'your App key'
	APP_SECRET = 'your App secret'
 
After that run 'orphilia.py --configuration' and click on the URL it gives you to confirm your access to Dropbox.
