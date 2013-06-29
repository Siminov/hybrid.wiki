Hybrid application is a combination of Native and Web. Siminov Hybrid Framework is build over Siminov Native ORM, therefore it provides both Web ORM as well as Native ORM features.

> <b>Note</b>
> If you are using Siminov Hybrid Framework then you don't have to explicitly initialize Siminov Native ORM because Hybrid will take care of that.


Initializing Siminov Native Framework is a two way of initialization through Native and Web.
- <b>Intialize Siminov Hybrid From Native When Application Starts:</b> Initialize Siminov Hybrid Framework by invoking initialize API of siminov.hybrid.Siminov class and provide ApplicationContext and WebView as a parameter to API. Internally Siminov Hybrid Framework will automatically initialize Siminov Native ORM.

```java
public class Siminov extends DroidGap {

	public void onCreate(Bundle savedInstanceState) { 

		super.onCreate(savedInstanceState);
		super.init();
		super.appView.getSettings().setJavaScriptEnabled(true);

		initializeSiminov();

		super.loadUrl("file:///android_asset/www/home.html");
		
	}


	private void initializeSiminov() {

		IInitializer initializer = siminov.hybrid.Siminov.initialize();
		
		initializer.addParameter(getApplicationContext());
		initializer.addParameter(super.appView);
		initializer.addParameter((Activity) this);
		
		initializer.start();
		
	}

	public void onDestroy() {
		super.onDestroy();
		
		System.exit(RESULT_OK);
	}
	
}
```

- <b>Initialize Siminov Hybrid From Web When Device Get Ready:</b> Intialize Siminov Hybrid Framework by invoking initialize API of Siminov function, once Siminov gets initialized you will get a call back in firstTimeSiminovInitialized/siminovInitialized Event Handler.


```javascript

	//Register Siminov.initialize API For Device Ready Event. 
	document.addEventListener("deviceready", Siminov.initialize, false);

			
	//Application Defined Event Handler. Once Siminov gets initialize this Event Handler will be invoked.
	function SiminovEventHandler() {

		this.firstTimeSiminovInitialized = function() {
			//Siminov Initialized.
		}
			
		this.siminovInitialized = function() {
			//Siminov Initialized.
		}
					
	}
```


> <b>Note</b>
> - If you use Siminov Hybrid Framework it is mandatory to register for Events.
> - If you use only Siminov Native ORM it is not mandatory to register for Events.
