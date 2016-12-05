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
</script>
<script src="https://miniclip.com/js/sdk/v1/miniclip.min.js" type="text/javascript" data-modules="ads,unity" ></script>
```