Alright, so I'm on a journey to figure out websockets! 
Specifically websockets for Blender 

##Starting 
I decided to look around for a bit and started with this [stack overflow question](http://stackoverflow.com/questions/4101621/python-3-1-error-while-adding-a-library-in-blender): 

I got a :
` Traceback (most recent call last):`
  `File "<blender_console>", line 1, in <module>`
`ImportError: No module named 'websockets'`


##Installing  pip with Blender

https://github.com/tltmedia/dk2-blender-java-web-sockets
>> according to this , there isn't an easy way to install packages inside blender… what? 
Really? 

So I installed virtualenv, (you can find more info here: 
https://virtualenv.pypa.io/en/latest/)
 and did a 

'virtualenv BL 
in the python directory of blender, then did a 
'source bin/activate  

So the virtualenv could be installed, then I installed websockets using :
'pip  installl websockets 
 and now the library is imported - it works! 

##Websockets
Okay, back to what I wanted to do, try that original code: 
http://aaugustin.github.io/websockets/

Okay, this initial websocket crashes blender. How do I make it so it doesn't crash blender? Perhaps start a new thread? 

Nah, that doesn't work, okay, I’m moving on to pyppet - to see if I can get this to work. 
… and… pyppet needs ubuntu , I'm on a mac, that doesn't work. 

##Moving to Websocketd: 
https://github.com/joewalnes/websocketd
This actually is quite nice - it provides an IO interface for console input and console output and makes that a websocket. 
Ah man this is a bit easier - not as much setup.  So I got output : 

'CONNECT
'MESSAGE: welcome!
'MESSAGE: hello count1
'MESSAGE: hello count2
'MESSAGE: hello count3
'MESSAGE: hello count4
'MESSAGE: hello count5
'MESSAGE: hello count6
'MESSAGE: hello count7
'MESSAGE: hello count8
'MESSAGE: hello count9
'MESSAGE: hello count10
'DISCONNECT

Next step: get input from web socket. 
Okay I think I found it here: 
http://stackoverflow.com/questions/1450393/how-do-you-read-from-stdin-in-python
Sys.stdin works 

For installing / using a wiki : 
I think I can update my site easier if it's just a github page: 
http://www.nomachetejuggling.com/2012/05/15/personal-wiki-using-github-and-gollum-on-os-x/

How do I connect to an API client using python? 

Ah pip install imgurpython

(python)MyMac:python rob$ pip freeze
asyncio==3.4.3
CherryPy==3.6.0
greenlet==0.4.5
imgurpython==1.1.5
numpy==1.9.2
requests==2.6.0
six==1.9.0
websocket-client==0.29.0
websockets==2.4


import base64
import json
import requests
from base64 import b64encode
client_id = 'my-client-id'
headers = {"Authorization": "Client-ID my-client-id"}
api_key = 'my-api-key'
url = "http://api.imgur.com/3/upload.json"
j1 = requests.post(
    url, 
    headers = headers,
    data = {
        'key': api_key, 
        'image': b64encode(open('1.jpg', 'rb').read()),
        'type': 'base64',
        'name': '1.jpg',
        'title': 'Picture no. 1'
    }
)

I'm at a stopping point - I have the blender file ready to go, I'm using 
Websocketd  for the python script  .


https://api.imgur.com/oauth2/addclient


## imgur and blender text
Okay , so I made some more progress on the websockets . I created a class that will output the text to object name s: 
I had to lookup class variables in python as a refresher
https://docs.python.org/3/tutorial/classes.html
And getters and setters too :
http://stackoverflow.com/questions/598077/why-does-foo-setter-in-python-not-work-for-me

Alright, now I have a method printing out to 3d text. 
'Text.PrintLine'

Now just adding in my unit tests:
https://docs.python.org/3/library/unittest.html

And… unit tests crash blender for some reason… maybe running them from the text view wasn't such a good idea… moving on 

Imgur uploading: 

kages/imgurpython/client.py", line 152, in make_request
    raise ImgurClientError(response_data['data']['error'], response.status_code)
imgurpython.helpers.error.ImgurClientError: (404) No album was found with the ID: renders
Error: Python script fail, look in the console for now...


no image albums...moving on...

