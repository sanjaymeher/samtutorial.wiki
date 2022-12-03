Reference : https://dzone.com/articles/design-patterns-for-microservices

# Decomposition Pattern 
1. **Business Capability**: Decomposing the departments and applications with the business capabilities. 
2. **DDD Pattern **( The GOD Class issue and resolved by dividing the enterprises into sub-domain-models . Bounded Contexts are build from the model) 
3. **Strangler Pattern** : Brownfield application (both monolith and microservice exist together till the monolith will be strangled)

# Integration Pattern 
	1. **API Gateway Pattern **( API for all DESKTOP, DOWN STEAM APPS, MOBILE APP different format and protocol , service or stream ) 
	2. **Aggragotor Pattern** ( combinign / fanout multiple service and do some aggregate function and logic to complete)
	3. **Client Side UI Integration Pattern** ( Angular, React with the SPA application ) Skeleton in the UI application level 

# Database Pattern 
	1. Database Per Microservice Pattern ( for new services and small applications and whereever possible)
	2. Shared Database Pattern ( whenever not feasible and limit to 2-3 DB instances) 
	3. CQRS Pattern : Common query responsibilty Pattern ( Divide the Command ( CREATE, MODIFY, DELETE) option in one place and Geting View for readonly 
	4. SAGA Pattern : Orchastration or Choreography Pattern . Happens commit on 2 phases. First phase has the actual logic and data implement and in the next phase for successful operation data is commited or else data is revoked with the compensatory request execution.   
# Observability Pattern 
	1. **Log Aggregation** : Single logging system for multiple services for check and debug ( logs application, network data,) AWS cloud watch 
	2. **Performance Matrices** : Alert and martrix check Performance of each deplypment unit, give information more specific  
	3. **Distributed tracing** : Single id for tracing the events / service 
	4. **Health Check** : Check the downtime of any application or impact analysis and fixes for notfication

# Cross Cutting Concern Pattern 
	1. **External Configuration** : Dev/test/staging/prod configuration can be configured and taken at the application run time. and integratioon with the devops 
	2. **Service Discovery** : for distributed and replicated deployment unit , the end points are registered by Eurkeka server and single endpoint is managed  
	3. **Circuit Breaker Pattern** : To reduce network congestion and early failover detect, the circuit breaker design pattern used to not propagate the service by timeout and threshold setting as per the application requirements  
	4. **Blue Green Deployment Pattern** : Replicate the complete deployment environment and move to the new deployment once the new versions are started .. 


