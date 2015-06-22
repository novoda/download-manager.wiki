You can change the maximum number of concurrent downloads in your application by adding a the following meta-data element into your `AndroidManifest.xml`:
 
 ```xml
 <meta-data
   android:name="com.novoda.downloadmanager.MaxConcurrentDownloads"
   android:value="3" />
 ```
 
 where here `3` represents the maximum number of concurrent downloads.