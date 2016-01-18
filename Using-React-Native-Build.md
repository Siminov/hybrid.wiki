* Download Core from [Build](http://siminov.com/build.html)
* Download Connect from [Build](http://siminov.com/build.html)
* Download Hybrid from [Build](http://siminov.com/build.html)
* Extract Hybrid build.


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

***

![Siminov Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/react_native_app_setup_4.png)

***

* Include Siminov Hybrid (Siminov.js) in your view.

***

![Siminov Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup_5.android.png)

***

* Invoke Siminov Initialization on device ready event.

```javascript
<script>
       document.addEventListener("deviceready", Siminov.initialize, false);
</script>
````

* Add Cordova Jar into your application libs folder.

***

![Siminov Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup_6.android.png)

***

* Include Coredova JS file Into Your Project

***

![Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup_7.android.png)

***
