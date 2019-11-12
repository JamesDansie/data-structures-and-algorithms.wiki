# Intent Filter
### Author: James Dansie
How to get your app to show up on the "share" list.
1. Add ```<intent-filter>``` to your dependencies in the activity in dependencies.
```Java
<activity android:name="ReplaceWithTheNameOfYourActivityYouWantToStart">
    <intent-filter>
        <action android:name="android.intent.action.SEND"/>
        <category android:name="android.intent.category.DEFAULT"/>
        <data android:mimeType="text/plain"/>
        <data android:mimeType="image/*"/>
    </intent-filter>
</activity>
```
2. Check for ```if(Intent.ACTION_SEND.equals(getIntent().getAction)) {do stuff}```

---
## References
1. https://developer.android.com/training/basics/intents/filters