# Hash
Example:返回一個URL的錨點部分。 假設當前的URL是 http://www.example.com/test.htm#part2:
````
var x = location.hash;
````
# Include Modules
要包含一個模塊，請使用``require()``函數，並輸入模塊的名稱:
````
var HTTP= require('HTTP');
````
現在你的應用程序可以訪問HTTP模塊，並且能夠創建一个伺服器:
````
http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/html'});
  res.end('Hello World!');
}).listen(8080);
````
