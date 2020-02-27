## Add the Jitpack repository to your project
```gradle
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

## Use Java 8 in your project
```gradle
android {
    ...
    compileOptions {
            sourceCompatibility JavaVersion.VERSION_1_8
            targetCompatibility JavaVersion.VERSION_1_8
        }
}
```

## Add the required dependencies to app module
```gradle
dependencies {
     implementation 'com.github.android-promise:database:1.0'
     implementation 'com.github.android-promise:commons:1.0'
}
```

## Initialize Promise in your application class
```java
@Override
  public void onCreate() {
    super.onCreate();
    Promise.init(this);
  }
```