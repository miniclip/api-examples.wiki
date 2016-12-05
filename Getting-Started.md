# Setup

```javascript
function mcReady()
{
    MC.init({
            ads: {
                videoAds: [ ['preroll', "https://ad-tag-url-here"] ],
                displayAds: [ ['slot1','/6355419/Travel/Europe/France/Paris', [300, 250]] ]
            }
        }, 
        onReady);
}

function onReady(){
   MC.ads.updateSlot('slot1', { bottom: 10, align:"center"});
   MC.ads.showAd('slot1');
}

(function(d, s, id, modules){
     var js, fjs = d.getElementsByTagName(s)[0];
     if (d.getElementById(id)) {return;}
     js = d.createElement(s); js.id = id;
     if (modules) js.setAttribute('data-modules', modules);
     js.src = "//miniclip.com/js/sdk/v1/miniclip.min.js";
     fjs.parentNode.insertBefore(js, fjs);
}(document, 'script', 'miniclipsdk', 'ads,unity'));
</script>
```