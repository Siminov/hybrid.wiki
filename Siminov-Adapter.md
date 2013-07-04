Hybrid Applications biggest challange is to communicate between different technologies. 

To overcome communication gap, Siminov has provided a layer know as Siminov Adapter Layer which is included in Siminov Hybrid Framework. It helps to remove communication barriers by providing a unique communication channel which talks to different technologies. Using this you can write any language code which communicate to different languages.

Siminov Adapter Layer depends on communication channel provided by native platform, it does not depend on 3rd party framework such as Phonegap Plugins to communicate between different technologies. Using this you can later use Siminov Hybrid Framework with other Open Source Project also like Appcelerator Titanium, etc.

## Using Siminov Adapter
It provides easy configuration to use Siminov Adapter Layer. Siminov Hybrid Framework have provided Hybrid Descriptor where you can define your adapter configuration.

Hybrid Descriptor is one which describes properties required to map Web to Native and vice-versa. It is optional descriptor.

```xml

						<!-- Design of HybridDescriptor.si.xml -->
 
<hybird-descriptor>

	<!-- Adapters -->
    <adapters>
        
	    <!-- Adapter -->
	    <adapter>
	        
	        <!-- General Adapter Properties -->
	        	<!-- Mandatory Field -->
	        <property name="name">adapter_name</property>
	        	
	        	<!-- Optional Field -->
	        <property name="description">adapter_description</property>
	        
	        	<!-- Mandatory Field -->
	        <property name="type">WEB-TO-NATIVE|NATIVE-TO-WEB</property>
	        
	        	<!-- Optional Field -->
	        <property name="map_to">name_of_adapter_class</property>
	
	        	<!-- Optional Field (DEFAULT: FALSE)-->
	        <property name="cache">true/false</property>
	        
	        <!-- Handlers -->
	        	<!-- Handler -->
	        <handlers>
	            
		        <handler>
		            
		            <!-- General Handler Properties -->
		            	<!-- Mandatory Field -->
		            <property name="name">handler_name</property>
		            
		            	<!-- Optional Field -->
		            <property name="description">handler_description</property>	            
			            	            
		            	<!-- Mandatory Field -->
		            <property name="map_to">name_of_handler_method</property>	            
		            
		            		            	            	           
		            <!-- Parameters -->
		            <parameters>
		                
		                <!-- Parameter -->
		                <parameter>
		                    
		                    	<!-- Mandatory Field -->
		                    <property name="name">name_of_parameter</property>
		                    
		                    	<!-- Mandatory Field -->
		                    <property name="type">parameter_type</property>
		                    
		                    	<!-- Optional Field -->
		                    <property name="description">description_of_parameter</property>
		                    
		                </parameter>
		                
		            </parameters>
		            
		            <return>
		                
		                	<!-- Mandatory Field -->
		                <property name="type">return_type</property>
		                
		                	<!-- Optional Field -->
		                <property name="description">return_data_description</property>
		                
		            </return>
		            
		        </handler>
		            
	        </handlers>
	
	    </adapter>

	    
        <!-- Adapter Paths -->
	    <adapter path="adapter_path" />
	    	        
    </adapters>
    

    <!-- Library Needed Under This HybridDescriptor -->
    <libraries>
        
        <library>full_path_of_library_descriptor_file</library>
        
    </libraries>
    
</hybird-descriptor>

```

```xml
                                           Example: Siminov Hybrid Template Application

<adapters>
    
	<adapter>
	    
	    <property name="name">SIMINOV</property>
	    <property name="description">Siminov Hybrid Handler</property>
	    <property name="type">WEB-TO-NATIVE</property>
	    <property name="map_to">siminov.hybrid.adapter.handlers.SiminovHandler</property>
	    		
	    <handlers>
	        
	        <handler>
	            
	            <property name="name">INITIALIZE-SIMINOV</property>
	            <property name="map_to">initializeSiminov</property>
	            <property name="description">Initialize Siminov</property>
				<property name="type">SYNC</property>
	            	            
	        </handler>
	        
	    </handlers>
	    	    
	</adapter>
	
	
	<adapter>
	    
	    <property name="name">SIMINOV-NATIVE-TO-WEB</property>
	    <property name="description">Siminov Hybrid Handler</property>
	    <property name="type">NATIVE-TO-WEB</property>
	    <property name="map_to">Adapter</property>
	    
	    <handlers>
	        
	        <handler>
	            
	            <property name="name">HANDLE-NATIVE-TO-WEB</property>
	            <property name="type">SYNC</property>
	            <property name="map_to">handle</property>
	            <property name="description">Handle Call From Native To Hybrid</property>
	            
	            <parameters>
	                
	                <parameter>
	                    
	                    <property name="type">java.lang.String</property>
	                    <property name="description">Action</property>
	                    
	                </parameter>
	
	                <parameter>
	                    
	                    <property name="type">java.lang.String</property>
	                    <property name="description">Data</property>
	                    
	                </parameter>
	                
	        	</parameters>
	            
	        </handler>
	    
	    </handlers>

	</adapter>

	
	<adapter>
    
	    <property name="name">SIMINOV-EXCEPTION-HANDLER</property>
	    <property name="description">Siminov Exception Handler</property>
	    <property name="type">NATIVE-TO-WEB</property>
	    <property name="map_to">SiminovExcpetionHandler</property>

	    <handlers>

	        <handler>

	            <property name="name">DISPLAY</property>
	            <property name="map_to">display</property>
	            <property name="description">Display Exception</property>

	            <parameters>

	                <parameter>

	                    <property name="type">java.lang.String</property>
	                    <property name="description">Data</property>

	                </parameter>

	        	</parameters>

	        </handler>


	    </handlers>

	</adapter>
		
</adapters>
```


## Hybrid Descriptor Elements

###### 1. Adapter Tag
Adapter allows Web and Native to work together that is normally not possible because of incompatible Technologies. Adapter basically maps JavaScript to Native and vice-versa.

- _**name**_*:  Name of Adapter. It is mandatory field.
- _**description**_*: Description about Adapter. It is optional field.
- _**type**_*: Type Of Adapter. It is mandatory field.

      - _**WEB-TO-NATIVE**_: It says this adapter maps JavaScript functions to Native functions.
      - _**NATIVE-TO-WEB**_: It says this adapter maps Native functions to JavaScript functions.

- _**map_to**_*:  Name of Class (Web/Native) mapped to this adapter. It is not mandatory field.
- _**cache**_*:  TRUE/FALSE: It says that adapter mapped to Class needs to be cached or not. It is optional field. Default is false.
     

###### 2. Handler Tag
Handler is one which handle request from WEB-TO-NATIVE or NATIVE-TO-WEB.

- _**name**_*:  Name of Handler. It is mandatory field.
- _**description**_*:  Description about Handler. It is optional field.
- _**map_to**_*:  Name of Handler function which handles request from WEB-TO-NATIVE or NATIVE-TO-WEB.

###### 3. Parameter
Parameters are bacially arguments passed to handler.

- _**name**_*:  Name of Parameter. It is mandatory field.
- _**description**_*:  Description about Parameter. It is optional field.
- _**type**_*:  Type of Parameter. It is mandatory field.

######4. Return
Return defines about data returned from handler.

- _**type**_*:  Type of Returned Data. It is mandatory field.
- _**description**_*:  Description about Return Data. It is optional field.


> <b>Note</b>
> - If you define Adapter in HybridDescriptor.si.xml file then define it in adapters TAG.
> - If you Adapter in seprate xml file then specify Adapter file path in HybridDescriptor.si.xml file.

######5. Libraries Tag
Library Descriptor Paths Needed Under This Database Descriptor.

- Provide full package name under which LibraryDescriptor.si.xml file is placed.