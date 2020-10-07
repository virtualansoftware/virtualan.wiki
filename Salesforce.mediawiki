	• Open API contract and/or WSDL can be converted as Virtualized Service with easy configuration.
	
	•  Live demo deployed in: 
		○ [https://sforce.virtualandemo.com/virtualan-ui](https://sforce.virtualandemo.com/virtualan-ui)
	
	•  To setup a virtualized service for Salesforce refer the following project:
		○ https://github.com/virtualansoftware/virtualan-wsdl-demo 
		○ Refer ReadMe:
		○ Reference documents: https://github.com/virtualansoftware/virtualan/wiki 

	• Add Soap Query API request and Response Mock for Salesforce PARTNER WSDL 
		○ Show Demo for sample Query SOAP API from URN:PARTNER.SOAP.SFORCE.COM WSDL:
		○ Use Type as "Response" and Content Type as "XML"
                ○ Request XML :
		<query xmlns="urn:partner.soap.sforce.com">    
		   <queryString>select FirstName, LastName, Age from Contact</queryString>
		</query>
		○ Response XML:
		<urn:queryResponse  xmlns:urn="urn:partner.soap.sforce.com" xmlns:urn1="urn:sobject.partner.soap.sforce.com">
			 <urn:result>
				<urn:done>false</urn:done>
				<urn:queryLocator>01g30000590JAAQ-3</urn:queryLocator>
				<urn:records>
				   <urn1:type>TYPE</urn1:type>
				   <urn1:fieldsToNull>Yes</urn1:fieldsToNull>
				   <urn1:Id>1234567889</urn1:Id>
				 </urn:records>
				<urn:size>10</urn:size>
			 </urn:result>
	     </urn:queryResponse>
	• SOAP Virtualized Webservice end point:
		○ https://sforce.virtualandemo.com/virtualan/ws/Soap/u/49.0
			§ OR
		○ https://sforce.virtualandemo.com/virtualan/ws  path must be:      
	• Open Api IOT Mock Endpoint:
		○ https://sforce.virtualandemo.com/swagger-ui/index.html?url=/yaml/IOT-connect-api-45.0/iot-connect-api-45.0.yaml 
