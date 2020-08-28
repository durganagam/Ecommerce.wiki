# Ecommerce Website
Sample ecommerce website

# Tecnology stack
* Java 8+
* Spring Boot 
* Microservices
* MongoDB
* Docker
* Kubernetes

# Phase 1
Create basic project structure for the following modules
* Customer Management
* Product Management
* Cart module 
* Payment module 
* Delivery management


Rest end points:

Validation 
    Error codes                        Messages                             Request                       Response
1.  if new phone number                Please Register                      Mobile number,name            201, User succesfully. 400+ invalid number.   
2.  invalid phone number               please check the entered number


1:  Sending sms   
    DB entry   - db down  
	send to resprective customer : we write logic to build sms request 
	
	Response manadatory
	 y -> acknowledgement +ve 
	 N -> retry     -ve 
	  
	  Moniter service type	 (3 times failed try after 1 hr. handle error notification condition: 10 users not able to login at the same time then send out a mail to service provider or admin)
	  Services stopped for your mobile number plz check (add it to web.xml or dispathcher servelt)  
	 
	navigate to next page only if acknowledgement is +ve
2:  Otp verification -> manual step
    verify the otp with db entry 
	y -> list page
	N -invalid otp
	
HTTP end points

Post - CreateUser(); 201, 400+
Post - VerifyUser(); --common method pre check boolean 
Post - UserLogin(); 200,204
Get  - ValidateLogin(); 200,204

