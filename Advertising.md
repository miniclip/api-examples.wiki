Make sure the **ads** module is activated when the SDK is loaded.

# Display Ads

## Configuration
Add the property **ads.displayAds** to the miniclipSDK initialization config.

```javascript
<script>
MC.init({
            ads: {
                displayAds: [
                    ['slot1','/6355419/Travel/Europe/France/Paris', [300, 250]],
                    ['leaderboard1','/6355419/Travel/Europe/France/Paris', [728, 90]]
                ]
            }
        }, 
        function(){
           MC.ads.updateSlot('slot1', { bottom: 10, align:"center"});
           MC.ads.showAd('slot1');
}); 
</script>
```
The above snippet initializes the SDK with a two display ads slots.
When declared in the sdk initialization config, the slots will be created in the DOM.

## Position Ads
By default they will be positioned in the top left corner.

Call [MC.ads.updateSlot](https://github.com/miniclip/api-examples/wiki/miniclipsdk/docs/mc/services/ads/SlotPlacementConfig.md) to set their position in the page.

`MC.ads.updateSlot( id:String, config )`
* id: Slot id to update
* config: Where to position the slot

```
{
   top: pixels from the top of the page
   bottom: pixels from bottom of page
   left: pixels from bottom of the page
   right: pixels to the right of page
   align: {
      'center': center the slot horizontally 
   }
}
```



# Video Ads

## Configuration
Add the property **ads.displayAds** to the miniclipSDK initialization config.

```javascript
<script>
MC.init({
            ads: {
                displayAds: [
                    ['slot1','/6355419/Travel/Europe/France/Paris', [300, 250]],
                    ['leaderboard1','/6355419/Travel/Europe/France/Paris', [728, 90]]
                ]
            }
        }, 
        function(){
           MC.ads.updateSlot('slot1', { bottom: 10, align:"center"});
           MC.ads.showAd('slot1');
}); 
</script>
```