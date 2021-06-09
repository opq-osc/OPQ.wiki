> 一般客户端的`EIO`是不允许被覆盖的,如若版本不支持自行降client版本即可(OPQ内置的服务端支持的协议为v3,框架默认`ws`不支持`wss`可以自行反代)
### CPP
```cpp
//C++ code for socket.io

sio::client h

//Connection
//Build Connection using URI, Query(optional), extra_headers(optional)

h.connect("url");

//Listeners

/*Bind with function pointer
void OnMessage(sio::event &)
{
}
h.socket()->on("new message", &OnMessage);
*/

/*Bind with lambda
h.socket()->on("login", [&](sio::event& ev)
{
   //handle login message
   //post to UI thread if any UI updating.
});
*/

/*Bind with member function
class MessageHandler
{
   public:
	void OnMessage(sio::event &);
};
MessageHandler mh;
h.socket()->on("new message",std::bind( &MessageHandler::OnMessage,&mh,std::placeholders::_1));
*/

h.socket()->on("OnGroupMsgs");

h.socket()->on("OnFriendMsgs");

h.socket()->on("OnEvents");


// for more information(API): https://github.com/socketio/socket.io-client-cpp

```


### DotNet
```c#
//.net code for socket.io

using Quobject.SocketIoClientDotNet.Client;

//Connection
var socket = IO.Socket("url");


// Listeners

socket.On(Socket.EVENT_CONNECT, () => {

});

socket.On("OnGroupMsgs", (data) => {
   Console.WriteLine(data);
   Console.ReadLine();
});

socket.On("OnFriendMsgs", (data) => {
   Console.WriteLine(data);
   Console.ReadLine();
});

socket.On("OnEvents", (data) => {
   Console.WriteLine(data);
   Console.ReadLine();
});

socket.On(Socket.EVENT_DISCONNECT, () => {
   socket.Disconnect();
});

//for more information: https://github.com/Quobject/SocketIoClientDotNet

```

### Dart
```dart
//Dart code for socket.io

//Connection
IO.Socket socket = IO.io("url");

// Listeners

socket.on("connect", (_) { print("connect"); });

socket.on("OnGroupMsgs", (data) => print(data));

socket.on("OnFriendMsgs", (data) => print(data));

socket.on("OnEvents", (data) => print(data));

socket.on("disconnect", (_) => print("disconnect"));

// for more information: https://github.com/rikulo/socket.io-client-dart
// how to pass query as options: https://github.com/rikulo/socket.io-client-dart/blob/master/lib/socket_io_client.dart

```

### Java
```java
//Java Socket.io code

//Connection
import io.socket.engineio.client.transports.WebSocket;


//Build Connection using URI, Query(optional), forceNew(optional), reconnection(optional), transports
socket = IO.socket("url");

//get a callback with Ack when the server received a message:
/*
socket.emit("foo", "woot", new Ack() {
  @Override
  public void call(Object... args) {
  }
});
*/

// ack from client to server
/*
socket.on("foo", new Emitter.Listener() {
  @Override
  public void call(Object... args) {
    Ack ack = (Ack) args[args.length - 1];
    ack.call();
  }
});
*/


//Listeners

socket.on("OnGroupMsgs", new Emitter.Listener(){
  @Override
  public void call(Object... args){
  }
}).on("OnFriendMsgs", new Emitter.Listener(){
  @Override
  public void call(Object... args){
  }
}).on("OnEvents", new Emitter.Listener(){
  @Override
  public void call(Object... args){
  }
});

socket.connect();

// for more information: https://github.com/socketio/socket.io-client-java

```

### JavaScript
```javascript
// JavaScript socket.io code

import io from "socket.io-client";

//Connection
const socket = io( "url", {
  "path": "/socket.io"
  "transports": ["false","websocket"]
});

// Listeners

socket.on("connect", (data) => {
  console.log("socket connected");
});

socket.on("OnGroupMsgs", (data) => {
  console.log(data)
});

socket.on("OnFriendMsgs", (data) => {
  console.log(data)
});

socket.on("OnEvents", (data) => {
  console.log(data)
});

socket.on("disconnect", () => {
  console.log("socket disconnected");
});

// for more information: https://github.com/socketio/socket.io-client/blob/master/docs/API.md
```

### Objective-C

```Objective-C
//Objective-C code for socket.io

@import SocketIO;

//Connection
NSURL* url = [[NSURL alloc]
initWithString:@"url"];
SocketManager* manager = [[SocketManager alloc] initWithSocketURL:url config: @{@"log": @YES, @"compress": @YES}];
SocketIOClient* socket = manager.defaultSocket;

// Listeners

[socket on:@"connect" callback:^(NSArray* data, SocketAckEmitter* ack)

[socket on:@"OnGroupMsgs" callback:^(NSArray* data, SocketAckEmitter* ack) {
	   double cur = [[data objectAtIndex:0] floatValue];

	  // [[socket emitWithAck:@"canUpdate" with:@[@(cur)]] timingOutAfter:0 callback:^(NSArray* data) {
	  //     [socket emit:@"update" with:@[@{@"amount": @(cur + 2.50)}]];
	  // }];

	[ack with:@[@"Your Text ", @"Ack"]];
   }];

[socket on:@"OnFriendMsgs" callback:^(NSArray* data, SocketAckEmitter* ack) {
	   double cur = [[data objectAtIndex:0] floatValue];

	  // [[socket emitWithAck:@"canUpdate" with:@[@(cur)]] timingOutAfter:0 callback:^(NSArray* data) {
	  //     [socket emit:@"update" with:@[@{@"amount": @(cur + 2.50)}]];
	  // }];

	[ack with:@[@"Your Text ", @"Ack"]];
   }];

[socket on:@"OnEvents" callback:^(NSArray* data, SocketAckEmitter* ack) {
	   double cur = [[data objectAtIndex:0] floatValue];

	  // [[socket emitWithAck:@"canUpdate" with:@[@(cur)]] timingOutAfter:0 callback:^(NSArray* data) {
	  //     [socket emit:@"update" with:@[@{@"amount": @(cur + 2.50)}]];
	  // }];

	[ack with:@[@"Your Text ", @"Ack"]];
   }];


[socket connect];

// for more information: https://github.com/socketio/socket.io-client-swift
```

### Python
```Python
# Python code for socket.io

from socketIO_client import SocketIO

# Connection
# if callback then use function : "fn"
def fn(*args):
    print("eventName", args)

with SocketIO('url', 8000) as socketIO:
# Listeners

socketIO.on("OnGroupMsgs", fn)   
socketIO.on("OnFriendMsgs", fn)   
socketIO.on("OnEvents", fn)   

# for more information: https://github.com/invisibleroads/socketIO-client
#注意版本！
#Flask-SocketIO==4.3.2
#python-engineio-3.14.2 
#python-socketio-4.6.1


"""
import eventlet
import socketio

sio = socketio.Server(logger=True, engineio_logger=True)
app = socketio.WSGIApp(sio, static_files={
    '/': {'content_type': 'text/html', 'filename': 'index.html'}
})


@sio.event
def connect(sid, environ):
    print('connect ', sid)


@sio.on('OnGroupMsgs', namespace='/')
def OnGroupMsgs(message):
    ''' 监听群组消息'''
    print(message)


@sio.on('OnFriendMsgs', namespace='/')
def OnFriendMsgs(message):
    ''' 监听好友消息 '''
    print(message)


@sio.on('OnEvents', namespace='/')
def OnEvents(message):
    ''' 监听相关事件'''
    print(message)


@sio.event
def disconnect(sid):
    print('disconnect ', sid)


if __name__ == '__main__':
    eventlet.wsgi.server(eventlet.listen(('', 9999)), app)
"""

from flask import Flask
from flask_socketio import SocketIO, emit

app = Flask(__name__)
app.config['SECRET_KEY'] = 'secret!'
socketio = SocketIO(app, logger=True, async_mode=None, engineio_logger=True)


@app.route('/')
def index():
    return 'ok'


@socketio.on('OnGroupMsgs')
def OnGroupMsgs(*message):
    print('OnGroupMsgs message')
    print(message)
   

@socketio.on('OnEvents')
def OnEvents(message):
    ''' 监听相关事件'''
    print(message)

@socketio.on('OnFriendMsgs')
def OnFriendMsgs(*message):
    print('OnFriendMsgs message')
    print(message)
if __name__ == '__main__':
    socketio.run(app, port=9999)
```

### Swift 
```Swift 
//Swift code for socket.io

import SocketIO

// Connection
let manager = SocketManager(socketURL: URL(string: "url")!, config: [
  .log(true),
  .compress
)]

let socket = manager.defaultSocket

// Listeners

socket.on(clientEvent: .connect){ data, ack in
		print("socket connected")}

socket.on("OnGroupMsgs") {data, ack in
		guard let cur = data[0] as? Double else { return }

// socket.emitWithAck("evnetName", cur).timingOut(after: 0) {data inn
		socket.emit("eventName", args)
// }
ack.with("Your Text", "Ack")
}

socket.on("OnFriendMsgs") {data, ack in
		guard let cur = data[0] as? Double else { return }

// socket.emitWithAck("evnetName", cur).timingOut(after: 0) {data inn
		socket.emit("eventName", args)
// }
ack.with("Your Text", "Ack")
}

socket.on("OnEvents") {data, ack in
		guard let cur = data[0] as? Double else { return }

// socket.emitWithAck("evnetName", cur).timingOut(after: 0) {data inn
		socket.emit("eventName", args)
// }
ack.with("Your Text", "Ack")
}

socket.connect()

// for more information: https://github.com/socketio/socket.io-client-swift
// for more information: https://github.com/socketio/socket.io-client-swift
```
### Golang
```golang
// 因为以前版本的socketio client可能会遇到无法收到消息的问题 所以建议直接使用现成的框架
package main

import (
	"crypto/tls"
	"encoding/json"
	"fmt"
	"io/ioutil"
	"iotqq/model"
	"log"
	"net/http"
	"net/url"
	"os"
	"runtime"
	"strconv"
	"strings"
	"time"

	"github.com/graarh/golang-socketio"
	"github.com/graarh/golang-socketio/transport"
)
func main() {
	var site string
	var port int
	port = 8888
	fmt.Println("IOTQQ插件 - 基于SocketIO V0.0.1")
	fmt.Println("作者:Enjoy")
	fmt.Println("\n请输入Iotqq的Web地址(无需http://和端口): ")
	fmt.Scan(&site)
	fmt.Println("\n请输入Iotqq的端口号: ")
	fmt.Scan(&port)
	fmt.Println("\n请输入QQ机器人账号: ")
	fmt.Scan(&qq)
	iotqq.Set(BotUrl, qq)
	runtime.GOMAXPROCS(runtime.NumCPU())
	BotUrl = site + ":" + strconv.Itoa(port)
	c, err := gosocketio.Dial(
		gosocketio.GetUrl(site, port, false),
		transport.GetDefaultWebsocketTransport())
	if err != nil {
		log.Fatal(err)
	}

	err = c.On("OnGroupMsgs", func(h *gosocketio.Channel, args interface{}) {
	})
	if err != nil {
		log.Fatal(err)
	}
	err = c.On("OnFriendMsgs", func(h *gosocketio.Channel, args interface{}) {
	})
	if err != nil {
		log.Fatal(err)
	}
	err = c.On(gosocketio.OnDisconnection, func(h *gosocketio.Channel) {
		log.Fatal("Disconnected")
	})
	if err != nil {
		log.Fatal(err)
	}
	err = c.On(gosocketio.OnConnection, func(h *gosocketio.Channel) {
		log.Println("连接成功")
	})
	if err != nil {
		log.Fatal(err)
	}
	time.Sleep(2 * time.Hour)
}
```