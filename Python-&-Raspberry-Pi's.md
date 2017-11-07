# Table of Contents
 - [Definition/Bounds](#definitionbounds)
 - [Ownership](#ownership)
 - [Research](#research)
   - Python
   - Socket Programming
 - (add items as needed)

# Definition/Bounds
This area includes useful information about programming in python, and about accessing the Raspberry Pi's hardware functions from python. There should be good libraries available. This should include information about the various input/output options (PWM, GPIO, I2C, ...) on the Pi's, and how to access them.

# Ownership
The Python & Raspberry Pi's domain is owned by Alex Vande Loo (@aavande).

# Research
[Coding Bat](http://codingbat.com/python) is a website that helps to walk you through the basics of coding either python or java. It allows you to make your own code, starting easy and getting gradually more difficult as it gives you specific tasks to do. [Code Academy](https://www.codecademy.com/learn/learn-python) is another good resource for those just starting code or needing a refresher. In this one it writes fairly substantial portions of the code for you and you just need to write the specific part they are teaching you about.


[This link](https://docs.python.org/2/howto/sockets.html) does a good job of explaining sockets. It has example code as to how to set them up and explains how to create and interact with the socket. [Here](https://pymotw.com/2/multiprocessing/communication.html) it explains how to run multiple processes at once or how to organize parallel processes into a sequence.

For a simple socket that can communicate strings on a local system, the following code can be used:

For the Server:


    import socket
    from threading import *
    
    serversocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    host = "127.0.0.1"
    port = 8000
    print (host)
    print (port)
    serversocket.bind((host, port))
    
    class client(Thread):
        def __init__(self, socket, address):
            Thread.__init__(self)
            self.sock = socket
            self.addr = address
            self.start()
    
        def run(self):
            while 1:
                m = self.sock.recv(1024).decode()
                print('Client sent:', m)
                self.sock.send(b'Recieved')
    
    serversocket.listen(5)
    print ('server started and listening')
    while 1:
        clientsocket, address = serversocket.accept()
        client(clientsocket, address)

For the Client:


    import socket
    import time
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    host ="127.0.0.1"
    port =8000
    s.connect((host,port))
    
    def ts(str):
       s.send(r.encode()) 
       data = ''
       data = s.recv(1024).decode()
       print (data)
    
    while 2:
       r = input('enter: ')
       ts(s)
    
    time.sleep(5)
    
    s.close ()

To use these the Server must be opened first. When the Client is opened there should be a command to enter. The string entered on the client side should be received on the server side.


[ researched information goes here, add sections/sub sections as desired ]
[ I recommend putting any good training/references here as links: ```[text](http://address.of/content)``` ]