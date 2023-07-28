Information on how to embed the instruments

# Embedding in Wordpress
Use an iFrame.
Add the following code to the body of the Wordpress page containing the embed:

```JavaScript
document.addEventListener('keydown',function(){
  document.querySelector('iframe').contentWindow.focus();
})