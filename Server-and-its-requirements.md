## Purpose of this article
Give information about the decisions we made and how we are going to use them.

## What kind of server do we need?

### Hardware
In [How to connect to multiple robots](https://github.com/HU-ICT-LAB/RobotWars/wiki/Connect-multiple-RoboMasters-to-a-single-point) we have learned that the amount of data that will need to be transferred is rather small. Because of this any regular modern laptop or computer is sufficient.

### Software
Since we just want to send requests and get some information in return an API is the best technology for our goal.

## Which technologies can be used?

Since the RoboMasters mainly use Python we will also be using Python for the API. To make our code reachable via API calls we need some sort of framework to be able to do this. [Flask](https://flask.palletsprojects.com/en/2.0.x/) is the go-to framework for this purpose. With Flask you can easily wrap Python functions in API calls.

For example, normal code would look like this:
```python
def hello_world():
    return "Hello, World!"
```

And when using Flask it would look like this:
```python
app = Flask(__name__)

@app.route("/hello_world")
def hello_world():
    return "Hello, World!"
```
This function can now be called from anywhere in the local network with [server_ip]/hello_world and it will return the text "Hello, World!".

So let's say we have an app running on a mobile device that is connected to the local network. From the app we can send a request to the server and the server will make the RoboMaster move forward.

![](https://i.ibb.co/17cmQNv/network-steps.png) 

## Sources
Ronacher, A. (2021). Welcome to Flask — Flask Documentation (2.0.x). Flask. Geraadpleegd op 17 november 2021, van https://flask.palletsprojects.com/en/2.0.x/


## Related issues
Issues: [#37](../issues/#37), [#12](../issues/#12)