
####Admob implementation
![ultimate_recyclerview](https://raw.githubusercontent.com/HKMOpen/UltimateRecyclerView/master/demo/adbanner.gif)
```java

 private AdView createadmob() {
        AdView mAdView = new AdView(this);
        mAdView.setAdSize(AdSize.MEDIUM_RECTANGLE);
        mAdView.setAdUnitId("__GOOGLE_AD_UNIT__ID__");
        mAdView.setLayoutParams(new ViewGroup.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.MATCH_PARENT));

        // Create an ad request.
        AdRequest.Builder adRequestBuilder = new AdRequest.Builder();

        if (admob_test_mode)
            // Optionally populate the ad request builder.
            adRequestBuilder.addTestDevice(AdRequest.DEVICE_ID_EMULATOR);

        // Start loading the ad.
        mAdView.loadAd(adRequestBuilder.build());
        return mAdView;
    }
    
   
```   
  wokring example 1 implementation of Admob banner with static Adview 
   ...oncreate
```java     
   
     /**
         * wokring example 1 implementation of Admob banner with static Adview
         */
        simpleRecyclerViewAdapter = new admobdfpadapter(createadmob(), 5, stringList);
        
``` 
working example 2 with multiple called Adviews        
```java        
        /**
         * working example 2 with multiple called Adviews
         */
        simpleRecyclerViewAdapter = new admobdfpadapter(createadmob(), 5, stringList, new AdmobAdapter.AdviewListener() {
            @Override
            public AdView onGenerateAdview() {
                return createadmob();
            }
        });
```