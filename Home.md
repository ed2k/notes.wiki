test tcp natty, from public vps to laptop behind home NAT router
run laptop side first, let SYN packet enable NAT to open port mapping
whithin short time, run vps side so that the SYN packet can go through the mapping

at vps run with 54555
```
import socket, time, sys

port = int(sys.argv[1])
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(('0.0.0.0', port))
print('send sync')
s.connect(('laptop-external-ip',port))

print ('after connect')
while True:
  s.send('HELLO')
  time.sleep(3)
```
at laptop run with 54555
```
import socket, sys

port = int(sys.argv[1])
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(('0.0.0.0', port))
# important to let it timeout, since we don't expect to receive SYNACK
s.settimeout(1)
print ('sync')
try:
 s.connect(('vps-ip',port))
except:
 pass

s.settimeout(None)
# recreate socket won't work
#s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
#s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
#s.bind(('0.0.0.0', port))

# listen won't work
#s.listen(5)
#(c, a) = s.accept()
c = s
print('run vps program now')

while True:
  buf = c.recv(5)
  print([buf])

```