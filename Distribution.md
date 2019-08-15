The latest versions of this library are distributed on Jitpack.io.

## Jitpack.io

Add below code to root build.gradle file  
```  
allprojects {  
  repositories {
    maven { url 'https://jitpack.io' }  
  }  
}
```  
Add below dependency to project specific build.gradle based on the Stable or Beta channel

### Stable Channel (Version 3.0)
```  
dependencies {  
  implementation 'com.github.midhunhk:ae-apps-library:V3.0.2'  
}  
```

### Beta Channel (Version 4.0)

#### All Library
You can use all of components from this library by using the below code.
```
dependencies {
  implementation 'com.github.midhunhk.ae-apps-library:v4.0.1-alpha.1'
}
```
#### Specific Components
With Version 4.0 of the library, now there is the option to load only specific features based on your needs.
Now you don't need to load the entire library. The `core` module is a required dependency.
```
dependencies {
  def libAeAppsVersion = 'v4.0.1-alpha.1'
  implementation "com.github.midhunhk.ae-apps-library:core:$libAeAppsVersion"
  implementation "com.github.midhunhk.ae-apps-library:contacts-api:$libAeAppsVersion"
  implementation "com.github.midhunhk.ae-apps-library:runtime-permissions:$libAeAppsVersion"
  implementation "com.github.midhunhk.ae-apps-library:multi-contact:$libAeAppsVersion"
  implementation "com.github.midhunhk.ae-apps-library:utilities:$libAeAppsVersion"
}
```

### Development Snapshot (Unstable)
The latest snapshot builds are available with the below settings.
https://jitpack.io/#midhunhk/ae-apps-library/juneberry-SNAPSHOT

```
  dependencies {
    implementation 'com.github.midhunhk.ae-apps-library:juneberry-SNAPSHOT'
  }
```

## JCenter
This library was earlier distributed through JCenter.
```
repositories {
  maven { 
    url  "http://dl.bintray.com/midhunhk/android-libraries"     
  }    
}    
```

```
dependencies {  
  implementation 'com.ae.apps:android-libraries:3.0.2'
}
```