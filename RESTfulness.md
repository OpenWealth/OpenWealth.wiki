**RESTfulness** is the degree to which an API adheres to the architectural principles of REST: resources are exposed via consistent URIs, interactions use standard HTTP methods, communication is stateless, and responses leverage standard status codes and representations.  

### 🔑 Core Aspects of RESTfulness

- **Resource orientation**  
  - Everything is modeled as a resource (e.g., `/users`, `/orders`).  
  - URIs identify resources, not actions.
  [What is a resource?](what-is-a-resource)

- **Uniform interface**  
  - Standard HTTP methods (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`) are used consistently.  
  - Clients interact in a predictable way across all resources.

- **Statelessness**  
  - Each request contains all necessary context; the server does not retain client state.  
  - This makes APIs scalable and resilient.

- **Representation of resources**  
  - Resources can be represented in formats like JSON or XML.  
  - Clients and servers exchange representations, not direct objects.

- **Use of HTTP status codes**  
  - Responses communicate outcomes clearly (`200 OK`, `201 Created`, `404 Not Found`, `400 Bad Request`).  
  - This reduces ambiguity for clients.

- **Layered system**  
  - REST allows intermediaries (proxies, caches) without changing client-server interaction.  
  - Improves scalability and performance.

- **Cacheability**  
  - Responses should define whether they are cacheable.  
  - Enables efficiency and reduces redundant calls.

### 📌 Takeaway
RESTfulness is about **consistency, simplicity, and scalability**. An API is considered “RESTful” when it faithfully applies these principles, making it predictable for developers, easy to integrate, and robust under load.  