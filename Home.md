Welcome to the SOA_Project_Smart_Bills wiki!
in this project we have 2 processes in jopera: get bills details and pay bills, we have 5 web services that are distributed between soap and rest.
- for get bills details process we have three rest web services, they all return a json object:
1. Get All Bill Service/AllBillsService2: this service should retrieve all bills details( in our case electric and water)
1. electricBill_service : it retrieve only electric bills details
1. waterBill_service: it retrieve only water bills details
 we also built a client app to test these electric and water APIs, the app is Anroid app:
Android_Client/smartBilling2/app	

* related to payment process we have two services, they are SOAP web services, we built them using WCF framework using ASP.NET
1. PayBills_WS web service: it's used for pay (you can use it for example for water or electric)
1. General_WCF_Service_For_Testing : it's a general web service that take two bool input parameters, we used it on JOpera as a simulation service for bank service on payment process.
