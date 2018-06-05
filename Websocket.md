HTTP connections are closed once the response is received.

HTTP response is only sent in response to HTTP request.

Web sockets keep the connection alive till the connection is killed explicitly either by client or server.

Use web sockets when you need real-time updates.

Once the web socket connection is established server can keep sending the data without explicit HTTP requests.

wss:// is how you will know if its connection through web sockets