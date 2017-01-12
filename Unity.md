**The sdk still needs to be initialized in the html template**
To use the sdk from unity make sure the **unity** module is activated when the SDK is loaded.

Import the [miniclipSDK unity wrapper](https://github.com/miniclip/api-examples/blob/master/miniclipsdk/miniclip_unity.zip) to your unity project.

Check the [unity sample](https://github.com/miniclip/api-examples/tree/master/miniclipsdk/samples/unity) to better understand how to integrate a unity project.

## Listen to Events
When using the provided C# Miniclip sdk lib, add an event delegate to listen for the sdk events and react to them.

```csharp
void Start(){
mc.MiniclipSdk sdk = mc.MiniclipSdk.GetInstance();
sdk.ads.events += OnEventHandler;
}

void OnEventHandler( string eventName , object eventData )
{
	switch(eventName){
	case mc.AdsService.AD_BLOCKED:
          // The user has an adblocker
	  break;
	case mc.AdsService.COMPLETE: 
          // A video Ad finished playing
          break;
	case mc.AdsService.STARTED:
          // a video Ad started
          break;
	case mc.AdsService.PREROLL_COMPLETE:
          // the preroll video finished
          break;
        case mc.AdsService.ERROR:
          Debug.Log("Error in video:" + ((string)eventData);
          break;
}
```

## Show/Hide/Refresh Ads
Like the js api, to show/hide a display ad call
```csharp
mc.MiniclipSdk sdk = mc.MiniclipSdk.GetInstance();

sdk.ads.showAd("slot1") // Show slot1 add
sdk.ads.refreshAd("slot1") // Refresh slot1 ad
sdk.ads.hideAd("slot2") // Hide slot2 add
```

## Show Video Ad

```csharp
mc.MiniclipSdk sdk = mc.MiniclipSdk.GetInstance();
sdk.ads.requestVideoAd("midroll")
```
If there is any ad to be played a `mc.AdsService.LOADED` event will be triggered.

Once the ad is complete a `mc.AdsService.COMPLETE` event will be triggered

