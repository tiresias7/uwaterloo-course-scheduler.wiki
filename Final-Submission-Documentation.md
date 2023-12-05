## Requirements

### Problem Description
The primary issue we aim to resolve is the challenge students face in selecting courses. Students often have multiple courses they are interested in but struggle to decide which ones to enroll in. They may have specific requirements or preferences, such as avoiding morning classes, accommodating a non-negotiable weekly event (e.g., every Wednesday afternoon), or wishing to attend classes with their friends. Our solution seeks to generate a class schedule that aligns as closely as possible with these preferences. Manually exploring all possible combinations or objectively evaluating each schedule to determine its suitability can be extremely difficult. Our platform addresses this challenge, making it feasible and more efficient.

Another problem we aim to solve is enhancing the visibility of class schedules among friends within the platform. This feature promotes collaborative learning and could potentially improve the efficiency of studying together.

### Target Users
Our target users are the students of the University of Waterloo, specifically those who have the option to choose their classes freely. 

### Major Features
- **Personal Account**: Users can create their own accounts to save and manage their class schedules.
- **Schedule Generation**: Users can generate class schedules based on their personal preferences.
- **View Friends' Schedules**: The platform allows users to view their friends' class schedules, facilitating collaborative study plans.
- **Sign-In/Sign-Off Services**: Secure login and logout functionality for user accounts.
- **Customizable User Interface**: Customizable UI colors to match user preferences.
- **Course Search Functionality**: Quick and easy search functionality to find out which classes are offered each semester.
- **Friend System**: Easy to send friend requests and manage the friend list, enhancing the social aspect of the platform.
- **Shareable Schedule Display**: An aesthetically pleasing schedule layout that users can easily share outside the platform, such as through screenshots.
- **Hover Effects for Course Details**: Interactive hover effects provide detailed information about courses, enhancing user experience.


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


## Discussion

### Adapting Our Approach: From Pair Programming to Flexibility

- We started with Pair Programming, trying it out between Ryan and Jason. But soon, we realized that we preferred working with a bit more freedom. Breaking tasks into smaller, individual parts made everyone's responsibilities clearer and work more manageable.

### The Power of Unit Testing

- We really saw the benefit of unit testing, especially in the early stages. It was Ryan who took the lead on this, focusing on the algorithms. His unit tests uncovered syntax errors, logical oversights, and unforeseen problems in the design early on, saving us from bigger headaches down the road.

### Learning From Our Features: The Good and the Not-Implemented

- Most of our features came to life just as we planned, but some, like 'Save Preferences', turned out to be more complex than we initially thought. We decided to drop it, learning that what looks simple on the surface can be quite intricate underneath. After gaining a deeper understanding of the system of software development, we believe we could estimate the time and effort required more accurately.

### Sprint 4: Keeping It Light and Effective

- In Sprint 4, we took a lighter approach, setting fewer tasks and concentrating on bugs and final touches. This really helped us. It gave us space to fine-tune things without feeling rushed, ensuring a smooth wrap-up for the final release.

### Best Practices and Keeping Communication Clear

- We skipped formal code reviews, trusting each other's expertise since we were mostly handling different parts of the project. But we didn't skimp on documentation and comments. This was crucial for understanding the code better and made discussing APIs and logic a lot easier.
- We made sure to accompany our code with thorough some documentation and comments. This was incredibly helpful for using APIs and understanding the logic behind the code, making future corrections and discussions much smoother.
- In one of our sprint meetings, we compiled comprehensive API documentation. This was a game-changer for front-end and back-end coordination, allowing us to work efficiently even before the APIs were fully implemented. Knowing what code to expect and what functions to implement made the whole process smoother and more intuitive.

### Reflections: What Worked and What We Learned

- Looking back, flexibility in how we worked, the early use of unit testing, and being realistic about resources stand out as our biggest takeaways.
- We learned a lot about adapting to each other's styles, the importance of not overloading sprints, and really thinking through the complexities of new features.

