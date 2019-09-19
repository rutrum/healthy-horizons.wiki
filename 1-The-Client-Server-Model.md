Browsing the web works uses the _client-server model_.  That is, a server, that is always running, stores all the website files and data.  When a client comes along, like a user's web browser, and makes a _request_ to the server, the server can respond the files and data the client wanted.

When you type `google.com` in the address bar, your browser creates a new request for the google homepage, and sends it to the Google webserver out on the internet.  Google receives this request, and sends back the webpage you asked for.  The server can handle many clients, and it always running.

Clients initiate requests to servers.  Servers handle requests from clients.

Clients and servers communicate with each other over the internet using the _HTTP protocol_.  Thats the `https://` you see before website URLs.  HTTP is simply a way of describing the information clients and servers want to send to each other.  Clients include the request URL in _HTTP requests_, and server include the file size, file type, and file content in the _HTTP response_.