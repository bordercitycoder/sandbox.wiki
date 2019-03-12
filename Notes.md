
After converting code over to AndroidX butterknife would not build.
- Changed to use Canary version of Android Studio
- added `'android.jetifier.blacklist=butterknife.*\.jar'`
- added new butter knife version
  `  def butterKnifeVersion = '10.1.0'`
    `implementation "com.jakewharton:butterknife:$butterKnifeVersion"`
    `annotationProcessor "com.jakewharton:butterknife-compiler:$butterKnifeVersion"`
- added
  `  classpath 'com.android.tools.build:gradle:3.5.0-alpha07'`
    `classpath 'com.jakewharton:butterknife-gradle-plugin:10.1.0'`