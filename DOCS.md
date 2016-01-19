# The OG router

**To use**

```bash
$ npm install og-router
```

```js
var Router = require(__dirname + 'og-router');  
var route = new Router();  
  
//Routes can be mapped like this: 
route.get('/home', 'www/home.html', function(){});
```





**METHODS**
***
```js
.setContentType(contentType); // Set the content type of all response headers   
```
`**contentType: **the content type you would like to set in string format`

***
```js

.setPublicFolder(pathToFolder); // Set the base folder of where html files are stored  
```
pathToFolder: The path to the folder that holds your HTML documents`

***
```.js
.get(path, fileToRender, callback);
```
path: the path of the request being made   
fil: a string containing the path of the HTML file to send as a response   
callback:a callback to execute before the HTML file it rendered   
***
```.js    
.post(path, fileToRender, callback);   
```
path: the path of the request being made   
fileToRender: a string containing the path of the HTML file to send as a response   
callback: a callback to execute before the HTML file it rendered   
***
```.js
.patch(path, fileToRender, callback);
```
path: the path of the request being made
fileToRender: a string containing the path of the HTML file to send as a response     
callback: a callback to execute before the HTML file it rendered    
***
```.js
.put(path, fileToRender, callback);   
path: the path of the request being made   
fileToRender: a string containing the path of the HTML file to send as a response   
callback: a callback to execute before the HTML file it rendered   
***
```.js
.delete(path, fileToRender, callback);   
```
path: the path of the request being made   
fileToRender: a string containing the path of the HTML file to send as a response   
callback: a callback to execute before the HTML file it rendered   