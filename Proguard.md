If you want to use proguard you need to protect the AUTHORITY constant from being inlined. You must use this in your proguard config:

```
-keepclassmembers class com.novoda.downloadmanager.Authority {
    static final java.lang.String AUTHORITY;
}
```