Welcome to the SOA_Project_Smart_Bills wiki!
in this project we have 2 processes in jopera: get bills details and pay bills, we have 5 web services that are distributed between soap and rest.
- for get bills details process we have three rest web services, they all return a json object:
1. Get All Bill Service/AllBillsService2: this service should retrieve all bills details( in our case electric and water)
1. electricBill_service : it retrieve only electric bills details
1. waterBill_service: it retrieve only water bills details
* we also built a client app to test these electric and water APIs, the app is Anroid app:
Android_Client/smartBilling2/app	

* related to payment process we have two services, they are SOAP web services, we built them using WCF framework using ASP.NET
1. PayBills_WS web service: it's used for pay (you can use it for example for water or electric)
1. General_WCF_Service_For_Testing : it's a general web service that take two bool input parameters, we used it on JOpera as a simulation service for bank service on payment process.
* we also built a desktop client app for testing both SOAP services: Desktop_Client

* related to JOpera files, for both two processes they are all reserved on this folder: JOpera Files
1. for details process the OML file is here: smartBillingSystem.oml
1. the log text file for testing the app on JOpera server: GerBillsService.txt
1. for payment process the OML file: PayBills_WSDL.xml.oml
1. the log text file for testing the process: GerBillsService.txt
1. the WSDL files: SOA_Project_Smart_Bills/JOpera Files/WSDL files/ 

* we recorded different videos for our work:
1. JOpera Get Bills Details: 
https://drive.google.com/open?id=1MVghu6gdeIVV7MjgbHREnvDuM4oCwZQe
1. JOpera payment process: 
https://drive.google.com/open?id=1jt8d9p1MsBXxu6-cemRvhCLHaaAcgGgj
1. Desktop Client Testing:
 https://drive.google.com/open?id=1kyH580oylYTXv94gC-CXHvboI8aDsfho
1. Android Client App: 
https://drive.google.com/open?id=1yV_5XzUSZcC3FzPmlh0XaRYCFc9OznP4