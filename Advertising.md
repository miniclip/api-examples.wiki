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

By default they will be positioned in the top left corner.

Calling ``MC.ads.updateSlot`` their position can be changed.


# Video Ads