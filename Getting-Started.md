# Setup

```javascript
function mcReady()
{
    MC.init({}, onReady);
}

function onReady(){
   console.log("== MC.init complete ==");
   console.log("version="+MC.version);
}

(function(d, s, id, modules){
     var js, fjs = d.getElementsByTagName(s)[0];
     if (d.getElementById(id)) {return;}
     js = d.createElement(s); js.id = id;
     if (modules) js.setAttribute('data-modules', modules.join(','));
     js.src = "miniclip.min.js";
     fjs.parentNode.insertBefore(js, fjs);
}(document, 'script', 'miniclipsdk'));
</script>
```

This code will init and initialize the sdk.