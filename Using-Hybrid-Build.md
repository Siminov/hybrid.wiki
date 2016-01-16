* Download Core from [Build](http://siminov.com/build.html)
* Download Connect from [Build](http://siminov.com/build.html)
* Download Hybrid from [Build](http://siminov.com/build.html)
* Extract Hybrid build.


**Android Sample:** Adding Hybrid build file into app

***

![Extract Siminov Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup_1.android.png)

***

***

![After Extracting Siminov Hybrid Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup_2.android.png)

***

* Add both **Native** and **Web** jar's into your application libs folder.

***

![After Extracting Siminov Hybrid Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup_3.android.png)

***

* Add Siminov Hybrid (Siminov.js) to your assets folder.

***

![Siminov Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/app_setup_4.android.png)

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




**iOS Sample:** Adding Hybrid build file into app

***

![Extract Siminov Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_hybrid_build_extract.ios.png)

***

***

![After Extracting Siminov Hybrid Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_hybrid_build_extracted.ios.png)

***

* Add both **Native** and **Hybrid** jar's into your application libs folder.

***

![After Extracting Siminov Hybrid Build] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_hybird_sample_application_add_siminov_jars.ios.png)

***

* Add Siminov Hybrid (Siminov.js) to your assets folder.

***

![Siminov Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_hybrid_sample_application_add_siminov_js_to_application_assets.ios.png)

***

* Include Siminov Hybrid (Siminov.js) in your view.

***

![Siminov Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_hybrid_sample_application_include_siminov_js_to_application_view.ios.png)

***

* Invoke Siminov Initialization on device ready event.

```javascript
<script>
       document.addEventListener("deviceready", Siminov.initialize, false);
</script>
````

* Add Cordova Jar into your application libs folder.

***

![Siminov Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_hybrid_sample_application_add_cordova_jar.ios.png)

***

* Include Coredova JS file Into Your Project

***

![Hybrid Sample Application] (https://raw.github.com/Siminov/hybrid/docs/github/v2.0/siminov_hybrid_sample_application_include_cordova_into_project.ios.png)

***

