## Architecture

The application logic and UI will be built using 5 primary class types: services, controllers, hooks, interfaces and components. There are also database classes but those are slightly more removed. 

**Services** will consist of any calls to external APIs or URLs and the functions to support them. These could involve fetching data and saving it within the application or sending data from within the application to an external destination. Service classes also would be used to interact with databases or internal storage.

**Controllers** will import the services and act as a bridge between the data and hooks. A controller's main function is to apply the business logic to the data, leveraging the functions exposed within the service or interact with the hooks allowing for modified data to be passed to the UI. This might include comparing data gotten from two service functions or calling an API endpoint, modifying the received data and then inserting it into the local database. It also might involve taking a user action from a hook and applying the intended logic or data to that action.

**Hooks**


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