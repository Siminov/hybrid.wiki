Database Mapping Descriptor is one which does ORM, it maps Java/JavaScript POJO class to database table.

```xml
		<!-- Design Of DatabaseMappingDescriptor.si.xml -->
<database-mapping-descriptor>

    <!-- General Properties Of Table And Class -->
    
	    <!-- TABLE_NAME: Mandatory Field -->
	    <!-- CLASS_NAME: Mandatory Field -->
	<entity table_name="name_of_table" class_name="mapped_pojo_java_class_name/mapped_pojo_javascript_class_name">
		
	    <!-- Column Properties Required Under This Table -->
	    
		<!-- Optional Field -->
		
			<!-- VARIABLE_NAME: Mandatory Field -->
			<!-- COLUMN_NAME: Mandatory Field -->
		<attribute variable_name="class_variable_name" column_name="column_name_of_table">
		    
			    <!-- Mandatory Field -->
			<property name="type">java_variable_data_type/javascript_variable_data_type</property>
			
				<!-- Optional Field (Default is false) -->
			<property name="primary_key">true/false</property>
			
				<!-- Optional Field (Default is false) -->
			<property name="not_null">true/false</property>
			
				<!-- Optional Field (Default is false) -->
			<property name="unique">true/false</property>
			
				<!-- Optional Field -->
			<property name="check">condition_to_be_checked (Eg: variable_name 'condition' value; variable_name > 0)</property>
			
				<!-- Optional Field -->
			<property name="default">default_value_of_column (Eg: 0.1)</property>
		
		</attribute>		

		
		
		<!-- Index Properties -->
				
		<!-- Optional Field -->
			<!-- NAME: Mandatory Field -->
			<!-- UNIQUE: Optional Field (Default is false) -->
		<index name="name_of_index" unique="true/false">
			<column>column_name_needs_to_add</column>
		</index>
		
		
		
		<!-- Map Relationship Properties -->
				
		<!-- Optional Field's -->	
		<relationships>
		    
			    <!-- REFER: Mandatory Field -->
			    <!-- REFER_TO: Mandatory Field -->
			<one-to-one refer="class_variable_name" refer_to="map_to_pojo_java_class_name/map_to_pojo_javascript_class_name" on_update="cascade/restrict/no_action/set_null/set_default" on_delete="cascade/restrict/no_action/set_null/set_default">
					
					<!-- Optional Field (Default is false) -->
				<property name="load">true/false</property>
			</one-to-one>		
			
				<!-- REFER: Mandatory Field -->
			    <!-- REFER_TO: Mandatory Field -->
			<one-to-many refer="class_variable_name" refer_to="map_to_pojo_java_class_name/map_to_pojo_javascript_class_name" on_update="cascade/restrict/no_action/set_null/set_default" on_delete="cascade/restrict/no_action/set_null/set_default">
					
					<!-- Optional Field (Default is false) -->
				<property name="load">true/false</property>
			</one-to-many>		

				<!-- REFER: Mandatory Field -->
			    <!-- REFER_TO: Mandatory Field -->
			<many-to-one refer="class_variable_name" refer_to="map_to_pojo_java_class_name/map_to_pojo_javascript_class_name" on_update="cascade/restrict/no_action/set_null/set_default" on_delete="cascade/restrict/no_action/set_null/set_default">
					
					<!-- Optional Field (Default is false) -->
				<property name="load">true/false</property>
			</many-to-one>		

				<!-- REFER: Mandatory Field -->
			    <!-- REFER_TO: Mandatory Field -->
			<many-to-many refer="class_variable_name" refer_to="map_to_pojo_java_class_name/map_to_pojo_javascript_class_name" on_update="cascade/restrict/no_action/set_null/set_default" on_delete="cascade/restrict/no_action/set_null/set_default">
					
					<!-- Optional Field (Default is false) -->
				<property name="load">true/false</property>
			</many-to-many>		
									
		</relationships>

	</entity>

</database-mapping-descriptor>

```


```xml

<database-mapping-descriptor>

	<entity table_name="LIQUOR" class_name="Liquor">
		
		<attribute variable_name="liquorType" column_name="LIQUOR_TYPE">
			<property name="type">String</property>
			<property name="primary_key">true</property>
			<property name="not_null">true</property>
			<property name="unique">true</property>
		</attribute>		

		<attribute variable_name="description" column_name="DESCRIPTION">
			<property name="type">String</property>
		</attribute>

		<attribute variable_name="history" column_name="HISTORY">
			<property name="type">String</property>
		</attribute>

		<attribute variable_name="link" column_name="LINK">
			<property name="type">String</property>
			<property name="default">www.wikipedia.org</property>
		</attribute>

		<attribute variable_name="alcholContent" column_name="ALCHOL_CONTENT">
			<property name="type">String</property>
		</attribute>

		<index name="LIQUOR_INDEX_BASED_ON_LINK" unique="true">
			<attribute>HISTORY</attribute>
		</index>

		<relationships>

		    <one-to-many refer="liquorBrands" refer_to="LiquorBrand" on_update="cascade" on_delete="cascade">
				<property name="load">true</property>
			</one-to-many>		
	
   		</relationships>
											
	</entity>

</database-mapping-descriptor>		
```

## Database Mapping Descriptor Elements

###### 1. Entity Tag
It map database table to its corresponding POJO class.

- _**table_name**_*: Name of table. It is mandatory field.
- _**class name**_*: Name of Java/JavaScript POJO class name which is to be mapped to table name. It is mandatory field.

> <b>Note</b>
> - <b>POJO Class:</b> It can be define in both Native and Web.
> - <b>Native Class:</b> If you mapped POJO class is in Native then use Java to define class. Specify full Java class path and name in class_name TAG.
> - <b>Web Class:</b> If you have mapped POJO class is in Web then use JavaScript to define class. Specify only JavaScript Function name in class_name TAG.
> - <b>Both (Native/Web) Class:</b> If you mapped POJO class is in both Native and Web then both Java and JavaScript to define classes. Specify full Java class path and name in class_name TAG, no need to define for JavaScript because Siminov will automatically assume same name for it.

###### 2. Attribute Tag
It map database table column to its corresponding variable of POJO class.

- _**column_name**_*: Name of column. It is mandatory field.
- _**variable_name**_*: Name of variable. It is mandatory field.

<p><b>Properties Of Attribute Tag</b>
- _**type**_*: Variable data type. It is mandatory property.

For more details see Data Type section of this developer guide.

> <b>Note</b>
> - <b>POJO Class:</b> It be define in both Native and Web.
> - <b>Native Class:</b> If you have mapped POJO class in Native then specify Java Variable data type.
> <br><b>Java Data Type's</b>
>   1. java.lang.int
>   2. java.lang.Integer
>   3. java.lang.long
>   4. java.lang.Long
>   5. java.lang.float
>   6. java.lang.Float
>   7. java.lang.boolean
>   8. java.lang.Boolean
>   9. java.lang.char
>   10. java.lang.Character
>   11. java.lang.String
>   12. java.lang.byte
>   13. java.lang.Byte
>   14. java.lang.void
>   15. java.lang.Void
>   16. java.lang.short
>   17. java.lang.Short
> - <b>Web Class:</b> If you have mapped POJO class in Web then specify JavaScript Variable data type.
> <br><b>JavaScript Data Type's</b>
>   1. String
>   2. Number
>   3. Boolean
>   4. Array
>   5. Object
>   6. Null
>   7. Undefined
> - <b>Native and Web Class:</b> If your mapped POJO class is in both Native and Web then only specify Java Variable data type, for JavaScript Siminov will take care.

- _**primary_key**_*: <b>TRUE/FALSE</b>. It defines whether the column is primary key of table or not. It is optional property. Default value is false.

- _**not_null**_*: <b>TRUE/FALSE</b>. It defines whether the column value can be empty or not. It is optional property. Default value is false.

- _**unique**_*: <b>TRUE/FALSE</b>. It defines whether the column value should be unique or not. It is optional property. Default value is false.

- _**default**_: It defines the default value of column. It is optional property.

- _**check**_: It is used to put condition on column value. It is optional property.


> <b>Note</b>: Application Developer can provide their own properties also, and by using following API's they can use properties.
> - <b>Get Properties - getProperties():</b> It will return all properties associated with Database Mapping Descriptor Column.
> - <b>Get Property - getProperty(Name of Property):</b> It will return property value associated with property name provided.
> - <b>Contains Property - containsProperty(Name of Property):</b> It will return TRUE/FALSE whether property exists or not.
> - <b>Add Property - addProperty(Name of Property, Value of Property ):</b> It will add new property to the  collection of Database Mapping Descriptor Column properties.
> - <b>Remove Property - removeProperty(Name of Property):</b> It will remove property from Database Mapping Descriptor Column properties based on name provided.

###### 3. Index Tag
It defines the structure of index needed on the table.

- _**name**_*: Name of the index. It is mandatory field.

- _**unique**_: <i>TRUE/FALSE</i>. It defines whether index needs to be unique or not. It is not mandatory property. Default value is false.

(A unique index guarantees that the index key contains no duplicate values and therefore every row in the table is in some way unique).

<p><b>Index Column Tag</b>
- _**column**_*: Name of columns included in index. Atleast one column should be included.

###### 4. Relationship Tag
It defines relationship between object. Relationship can be of four types:

- _**One To One Relationship (one-to-one)**_: In a one-to-one relationship, each row in one database table is linked to one and only one other row in another table.

- _**One To Many Relationship (one-to-many)**_: In a one-to-many relationship, each row in the related to table can be related to many rows in the relating table. This effectively save storage as the related
record does not need to be stored multiple times in the relating table.

- _**Many To One Relationship (many-to-one)**_: In a many-to-one relationship one entity (typically a column or set of columns) contains values that refer to another entity (a column or set of columns) that has unique values.

- _**Many To Many Relationship (many-to-many)**_: In a many-to-many relationship, one or more rows in a table can be related to 0, 1 or many rows in another table. A mapping table is required in order to implement such a relationship.


<p><b>Relationship Attributes</b>

- _**refer**_*: Name of variable which needs to be mapped. It is mandatory field.

- _**refer_to**_*: Class name of mapped variable. It is mandatory field.

> <b>Note</b>
> - <b>POJO Class:</b> It can be define in both Native and Web.
> - <b>Native Class:</b> If you have mapped POJO class in Native then specify Java class path and name in refer_to TAG.
> - <b>Web Class:</b> If you have mapped POJO class in Web then specify only JavaScript function name in refer_to TAG.
> - <b>Both (Native/Web) Class:</b> If you have mapped POJO class in both Native and Web then specify full Java class path and name in refer_to TAG, no need to define for JavaScript because Siminov will automatically assume same name for it.


- _**on_update**_*: <i>cascade/restrict/no action/set null/set_default</b>. It defines action needs to be done, when update occur.

- _**on_delete**_*: <i>cascade/restrict/no action/set null/set_default</b>. It defines action needs to be done, when delete occur.


<p><b>Relationship Properties</b>

- _**load**_*: It defines whether it need to be load or not.

> <b>Note</b>
> - Application developer can assign any name to DatabaseMappingDescriptor.si.xml file.
> - It descriptor le should be in same place as per defined in DatabaseDescriptor.si.xml file.


## Example: Siminov Web Sample Application - Database Mapping Descriptor

![Siminov Web Sample Application] (https://raw.github.com/Siminov/android-web/doc-resources/github-wiki-resources/siminov_web_sample_database_descriptor_mapping_path_example.png "Siminov Web Sample Application")