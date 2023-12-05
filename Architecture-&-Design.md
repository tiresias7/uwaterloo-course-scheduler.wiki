## Design

### Design Patterns Used

- **Factory Method for Preferences**:
  - Facilitates handling various types of preferences.
  - Preferences inherit from a common class, simplifying the creation of specific preference types using a tag.

- **Singleton Pattern in Caching**:
  - Applied in global caching mechanisms, such as course name and information caches.
  - Ensures a single, globally shared instance of each cache.

- **Observer Pattern for User Sign-In**:
  - Triggers immediate execution of tasks like data fetching when a user sign-in is observed.

- **Command Pattern in Networking**:
  - Utilized in the networking service to handle requests.
  - Request parameters are treated as objects, allowing for efficient management and execution of network operations.

### Architectural Style

- Our architectural style involves separation of concerns and communication between different parts of the system. Our Layered Architecture consists of all the four layers mentioned in class: Presentation, Business, Persistence, and Database.

### Data Flow

- A typical data flow example in our application:
  - **User Interaction**: The user selects a course in the frontend.
  - **Request to Server**: The frontend sends a request to the server with the selected course details.
  - **Server Processing**: The server parses the course code and category, then sends a request to the database.
  - **Database Fetching**: After fetching data from the database, the response is sent back not directly to the frontend but stored in the cache.
  - **Server Response**: The server sends a response to the frontend, indicating that the request has been processed.
  - **Cache Storage**: The data fetched from the database is stored in the cache.
  - **Algorithm Processing**: When the user triggers an action like generating a schedule, the backend algorithm accesses this data from the cache.
  - **Final Display**: The algorithm calculates and sends the result back to the frontend, where it undergoes data conversion and is finally displayed to the user.

### Modularization

- We emphasized modularization throughout our project, ensuring that different components and functionalities are well-organized and easily accessible. This approach not only made our code more manageable but also clarified responsibilities within the team.

### Low Coupling and High Cohesion

- Maintaining low coupling and high cohesion was a key focus. This strategy made our code easier to read and manage, enhancing overall maintainability and scalability.

### Technical Decisions

- **Use of Kotlin Coroutines**:
  - Chose to implement Kotlin coroutines, recognizing the trade-offs in debugging complexity.
  - This decision significantly improved user experience, enabling smoother, non-blocking user interfaces, like interactive sign-in processes with loading animations and backend authentication running concurrently.

- **Caching Mechanism**:
  - Implemented caching to enhance user experience and performance.
  - This allowed us to avoid repetitive operations and provided a convenient storage solution for data fetched asynchronously.
  - Especially beneficial in functionalities like schedule generation, where course information can be pre-fetched and stored, reducing waiting times during actual operation execution.

### Focus on Smooth User Experience

- Our design choices were driven by the goal of providing a seamless and smooth user experience. The use of Kotlin coroutines and caching played a crucial role in achieving this, ensuring responsive interfaces and high-performance backend operations.
