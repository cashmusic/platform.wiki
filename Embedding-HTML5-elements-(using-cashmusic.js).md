Elements can be embedded via HTML5 in a number of different ways. 
  
## Standard (non-AJAX page loading)
The default method, as given in the platform, places the contents of the element in an iFrame immediately after the embed code:
``` javascript
<script type="text/javascript" src="http://domain.com/cashmusic/public/cashmusic.js"></script>
<script type="text/javascript">window.cashmusic.embed('http://domain.com/cashmusic/public/','1');</script>
```
  
Elements can also be embedded in lightbox pop-ups like so: 
``` javascript
<script type="text/javascript" src="http://domain.com/cashmusic/public/cashmusic.js"></script>
<script type="text/javascript">
   window.cashmusic.embed('http://domain.com/cashmusic/public/','1',false,true,'Open element link text');
</script>
```
  
## As part of an AJAX page load
During non-AJAX loads we use the the script tags themselves to figure out where the element should be injected. When loading page content via AJAX you need to add a target to the embed call, telling the element where to appear. And because scripts won't be loaded synchronously we also need to use callbacks to make sure the window.cashmusic object is available. The simplest way is using jQuery: 

``` javascript
<div id="element-space"></div>
<script type="text/javascript">
$.getScript("http://domain.com/cashmusic/public/cashmusic.js", function(){
   window.cashmusic.embed('http://domain.com/cashmusic/public/','1','#element-space');
});
</script>
```
  
The same idea without jQuery would look something like this:
``` javascript
<div id="element-space"></div>
<script type="text/javascript">
(function(url,callback){
   var head = document.getElementsByTagName('head')[0];
   var script = document.createElement('script');
   script.type = 'text/javascript';
   script.src = url;

   script.onreadystatechange = callback;
   script.onload = callback;

   head.appendChild(script);
}(
   'http://domain.com/cashmusic/public/cashmusic.js', 
   function(){window.cashmusic.embed('http://domain.com/cashmusic/public/','1','#element-space');}
));
</script>
```
(For a more detailed explanation of what's going on above, see here: http://stackoverflow.com/a/950146)