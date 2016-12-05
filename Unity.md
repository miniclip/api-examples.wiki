
To use the miniclipsdk from unity make sure the **unity** module is activated when the SDK is loaded.

Check the [unity sample](https://github.com/miniclip/api-examples/tree/master/miniclipsdk/samples/unity) to better understand how to integrate a unity project.

## Listen to Events
When using the provided C# Miniclip sdk lib, add an event delegate to listen for the sdk events and react to them.

```csharp
void Start(){
mc.MiniclipSdk sdk = mc.MiniclipSdk.GetInstance();
sdk.ads.events += OnEventHandler;
}

void OnEventHandler( string eventName )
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
}
```

## Show/Hide/Refresh Ads
Like the js api, to show/hide a display ad call `mc.MiniclipSdk.GetInstance().ads.showAd(slotId)`, `mc.MiniclipSdk.GetInstance().ads.hideAd(slotId)` or `mc.MiniclipSdk.GetInstance().ads.refreshAd(slotId)` respectively

## Show Video Ad
Eg:
```csharp
mc.MiniclipSdk sdk = mc.MiniclipSdk.GetInstance();
sdk.ads.requestVideoAd("midroll")
```

