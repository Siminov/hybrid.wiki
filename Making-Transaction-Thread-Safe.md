By default any transaction executed on database is not thread safe, android provides API to make all transaction thread-safe by using locks around critical sections. This is pretty expensive, so if you know that your DB will only be used by a single thread then you should not use this in your application.

<b>Android API</b>: setTransactionSafe Enable/Disable

```java
	public void setTransactionSafe (boolean isTransactionsafe);
```

Configuring transaction thread-safe in Siminov. To enable/disable transaction thread-safe in Siminov you have to use property is locking required defined in DatabaseDescriptor.si.xml file.

***

![Siminov Web Sample Application - IS Locking Enable] (https://raw.github.com/Siminov/android-web/doc-resources/github-wiki-resources/siminov_web_sample_application_is_transaction_safe_example.png "Siminov Web Sample Application - Is Transaction Safe Enable")

***