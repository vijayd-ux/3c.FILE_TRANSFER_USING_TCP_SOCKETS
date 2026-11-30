# 3c.CREATION FOR FILE TRANSFER USING TCP SOCKETS
## AIM
To write a python program for creating File Transfer using TCP Sockets Links
## ALGORITHM:
1. Import the necessary python modules.
2. Create a socket connection using socket module.
3. Send the message to write into the file to the client file.
4. Open the file and then send it to the client in byte format.
5. In the client side receive the file from server and then write the content into it.
## PROGRAM
###SERVER
```pyhton

import socket

s = socket.socket()
s.bind(('localhost', 1234))
s.listen(1)

c, addr = s.accept()

f = open("sample.txt", "rb")
data = f.read()
c.sendall(data)

f.close()
c.close()
s.close()

###CLIENT

import socket

s = socket.socket()
s.connect(('localhost', 1234))

f = open("received.txt", "wb")

while True:
    data = s.recv(1024)
    if not data:
        break
    f.write(data)

f.close()
s.close()
```

## OUPUT

<img width="194" height="92" alt="image" src="https://github.com/user-attachments/assets/81d79178-7605-45a6-bdfa-7df704706d88" />

## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
