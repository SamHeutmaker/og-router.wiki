# The OG router

**To use**

$ npm install og-router<br/>

var Router = require(__dirname + 'og-router');  <br>
var route = new Router();   <br>
//Routes can be mapped like this:  <br>
route.get('/home', 'www/home.html', function(){});<br>






**METHODS**
***
> .setContentType(contentType); // Set the content type of all response headers <br/>
contentType: the content type you would like to set in string format <br/>

> .setPublicFolder(pathToFolder); // Set the base folder of where html files are stored  
pathToFolder: The path to the folder that holds your HTML documents

> .get(path, fileToRender, callback);<br/>
path: the path of the request being made<br/>
file: a string containing the path of the HTML file to send as a response<br/>
callback: a callback to execute before the HTML file it rendered<br/><br/>
> .post(path, fileToRender, callback);<br/>
path: the path of the request being made<br/>
file: a string containing the path of the HTML file to send as a response<br/>
callback: a callback to execute before the HTML file it rendered<br/><br/>
> .patch(path, fileToRender, callback);<br/>
path: the path of the request being made<br/>
file: a string containing the path of the HTML file to send as a response<br/>
callback: a callback to execute before the HTML file it rendered<br/><br/>
> .put(path, fileToRender, callback);<br/>
path: the path of the request being made<br/>
file: a string containing the path of the HTML file to send as a response<br/>
callback: a callback to execute before the HTML file it rendered<br/><br/>
> .delete(path, fileToRender, callback);<br/>
path: the path of the request being made<br/>
file: a string containing the path of the HTML file to send as a response<br/>
callback: a callback to execute before the HTML file it rendered<br/>