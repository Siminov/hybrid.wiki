* Download Core from [Build](http://siminov.com/build.html)
* Download Connect from [Build](http://siminov.com/build.html)
* Download Web from [Build](http://siminov.com/build.html)
* Extract Web build.


**Android Sample:** Adding Web build file into app

***

![Extract Siminov Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup_1.android.png)

***

***

![After Extracting Siminov Web Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup__2.android.png)

***

* Add both **Native** and **Web** jar's into your application libs folder.

***

![After Extracting Siminov Web Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup__3.android.png)

***

* Add Siminov Web (Siminov.js) to your assets folder.

***

![Siminov Web Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup_4.android.png)

***

* Include Siminov Web (Siminov.js) in your view.

***

![Siminov Web Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup_5.android.png)

***

* Invoke Siminov Initialization on device ready event.

```javascript
<script>
       document.addEventListener("deviceready", Siminov.initialize, false);
</script>
````

* Add Cordova Jar into your application libs folder.

***

![Siminov Web Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup_6.android.png)

***

* Include Coredova JS file Into Your Project

***

![Web Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup_7.android.png)

***




**iOS Sample:** Adding Web build file into app

***

![Extract Siminov Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_web_build_extract.ios.png)

***

***

![After Extracting Siminov Web Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_web_build_extracted.ios.png)

***

* Add both **Native** and **Web** jar's into your application libs folder.

***

![After Extracting Siminov Web Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_web_sample_application_add_siminov_jars.ios.png)

***

* Add Siminov Web (Siminov.js) to your assets folder.

***

![Siminov Web Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_web_sample_application_add_siminov_js_to_application_assets.ios.png)

***

* Include Siminov Web (Siminov.js) in your view.

***

![Siminov Web Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_web_sample_application_include_siminov_js_to_application_view.ios.png)

***

* Invoke Siminov Initialization on device ready event.

```javascript
<script>
       document.addEventListener("deviceready", Siminov.initialize, false);
</script>
````

* Add Cordova Jar into your application libs folder.

***

![Siminov Web Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_web_sample_application_add_cordova_jar.ios.png)

***

* Include Coredova JS file Into Your Project

***

![Web Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_web_sample_application_include_cordova_into_project.ios.png)

***

