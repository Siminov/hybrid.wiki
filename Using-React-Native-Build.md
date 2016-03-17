* Download Core from [Build](http://siminov.github.io/build.html)
* Download Connect from [Build](http://siminov.github.io/build.html)
* Download Hybrid from [Build](http://siminov.github.io/build.html)
* Extract Hybrid build.


**Android Sample:** Adding Hybrid build file into app

***

![Extract Siminov Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/react_native_app_setup_1.png)

***

***

![After Extracting Siminov Hybrid Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/react_native_app_setup_2.android.png)

***

* Add both Hybrid.aar build file into your app project

***

![After Extracting Siminov Hybrid Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/react_native_app_setup_3.android.png)

***


* Add React Native Interceptor objective-c class into your app

![Siminov Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/react_native_app_setup_5.android.png)

***


* Add npm Siminov module into your project

```java

npm install siminov

```

![Siminov Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/react_native_app_setup_4.png)

***


* Invoke Siminov Initialization once app is ready.

```javascript

    var callback = new Callback();
    callback.onSuccess = function() {

    }

    Siminov.initializeAsync(callback);

````

***

**iOS Sample:** Adding Hybrid build file into app

***

![Extract Siminov Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/react_native_app_setup_1.png)

***

***

![After Extracting Siminov Hybrid Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/react_native_app_setup_2.png)

***

* Add both **include** and **libHybrid.a** files into your iOS app

***

![After Extracting Siminov Hybrid Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/react_native_app_setup_3.png)

***

* Add npm Siminov module into your project

```java

npm install siminov

```

![Siminov Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/react_native_app_setup_4.png)

***


* Add React Native Interceptor objective-c class into your app

![Siminov Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/react_native_app_setup_5.png)

***

* Invoke Siminov Initialization once app is ready.

```javascript

    var callback = new Callback();
    callback.onSuccess = function() {

    }

    Siminov.initializeAsync(callback);

````

***
