## Architecture

The application logic and UI will be built using 5 primary class types: services, controllers, hooks, interfaces and components. There are also database classes but those are slightly more removed. 

**Services** will consist of any calls to external APIs or URLs and the functions to support them. These could involve fetching data and saving it within the application or sending data from within the application to an external destination. Service classes also would be used to interact with databases or internal storage.

**Controllers** will import the services and act as a bridge between the data and the application UI and hooks. A controller's main function is to apply the business logic to the data leverage the functions exposed within the service. This might include comparing data gotten from two service functions or calling an API endpoint, modifying the received data and then inserting it into the local database. 


### Comparison Tables

Listed are some tables which provide comparisons of components and their use cases to help distinguish what should go where.

|Component | Responsibility|
|----------|---------------|
|Service | Fetches data from API |
Controller | Manages fetching logic and caches data |
Hook | Provides React-friendly access to weather data |
Interface | Creates a 'contract' defining how component will behave | 
Component | Uses the hook to display weather |

|	| Service | Controller |
|-------|---------|------------|
| **Purpose** |Handles business logic and external interactions (APIs, databases, etc.)	| Manages interactions between services and UI/components |
**Responsibilities** | Fetching, processing, caching data; interacting with APIs | Calling services, applying logic, and updating UI/state |
**Access** | Can be called by multiple controllers or components | Typically used by UI components or hooks |
**Structure** | Stateless or stateful class with reusable methods | A class that orchestrates service calls and processes responses |
**Visibility** | Internal logic (fetching, processing) stays inside	| Exposes structured methods to UI/hooks |