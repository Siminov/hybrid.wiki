* Download Siminov ORM jar from http://siminov.github.io/android-hybrid/builds.html
* Download Siminov Connect build from http://siminov.github.io/android-hybrid/builds.html
* Download Siminov Hybrid build from http://siminov.github.io/android-hybrid/builds.html
* Extract Siminov Hybrid build into folder.

***

![Extract Siminov Build] (https://raw.github.com/Siminov/android-hybrid/doc-resources/github-wiki-resources/siminov_hybrid_build_extract.png)

***

***

![After Extracting Siminov Hybrid Build] (https://raw.github.com/Siminov/android-hybrid/doc-resources/github-wiki-resources/siminov_hybrid_build_extracted.png)

***

* Add both <b>Native</b> and <b>Hybrid</b> jar's into your application libs folder.

***

![After Extracting Siminov Hybrid Build] (https://raw.github.com/Siminov/android-hybrid/doc-resources/github-wiki-resources/siminov_hybrid_template_application_add_siminov_jars.png)

***

* Add Siminov JavaScript (Siminov.js) to your assets folder.

***

![Siminov Hybrid Template Application] (https://raw.github.com/Siminov/android-hybrid/doc-resources/github-wiki-resources/siminov_hybrid_template_application_add_siminov_js_to_application_assets.png)

***

* Include Siminov JavaScript (Siminov.js) in your view.

***

![Siminov Hybrid Template Application] (https://raw.github.com/Siminov/android-hybrid/doc-resources/github-wiki-resources/siminov_hybrid_template_application_include_siminov_js_to_application_view.png)

***

* Invoke Siminov Initialization on device ready event.

```javascript
<script>
       document.addEventListener("deviceready", Siminov.initialize, false);
</script>
````

* Add Cordova Jar into your application libs folder.

***

![Siminov Hybrid Template Application] (https://raw.github.com/Siminov/android-hybrid/doc-resources/github-wiki-resources/siminov_hybrid_template_application_add_cordova_jar.png)

***

* Include Coredova JS file Into Your Project

***

![Siminov Hybrid Template Application] (https://raw.github.com/Siminov/android-hybrid/doc-resources/github-wiki-resources/siminov_hybrid_template_application_include_cordova_into_project.png)

***
