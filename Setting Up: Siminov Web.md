* Download Siminov Core jar from http://siminov.github.io/android-web/builds.html
* Download Siminov Connect build from http://siminov.github.io/android-web/builds.html
* Download Siminov Web build from http://siminov.github.io/android-web/builds.html
* Extract Siminov Web build into folder.

***

![Extract Siminov Build] (https://raw.github.com/Siminov/android-web/doc-resources/github-wiki-resources/siminov_web_build_extract.png)

***

***

![After Extracting Siminov Web Build] (https://raw.github.com/Siminov/android-web/doc-resources/github-wiki-resources/siminov_web_build_extracted.png)

***

* Add both <b>Native</b> and <b>Web</b> jar's into your application libs folder.

***

![After Extracting Siminov Web Build] (https://raw.github.com/Siminov/android-web/doc-resources/github-wiki-resources/siminov_web_sample_application_add_siminov_jars.png)

***

* Add Siminov Web (Siminov.js) to your assets folder.

***

![Siminov Web Sample Application] (https://raw.github.com/Siminov/android-hybrid/doc-resources/github-wiki-resources/siminov_web_sample_application_add_siminov_js_to_application_assets.png)

***

* Include Siminov Web (Siminov.js) in your view.

***

![Siminov Web Sample Application] (https://raw.github.com/Siminov/android-web/doc-resources/github-wiki-resources/siminov_web_sample_application_include_siminov_js_to_application_view.png)

***

* Invoke Siminov Initialization on device ready event.

```javascript
<script>
       document.addEventListener("deviceready", Siminov.initialize, false);
</script>
````

* Add Cordova Jar into your application libs folder.

***

![Siminov Web Sample Application] (https://raw.github.com/Siminov/android-web/doc-resources/github-wiki-resources/siminov_web_sample_application_add_cordova_jar.png)

***

* Include Coredova JS file Into Your Project

***

![Siminov Web Sample Application] (https://raw.github.com/Siminov/android-web/doc-resources/github-wiki-resources/siminov_web_sample_application_include_cordova_into_project.png)

***