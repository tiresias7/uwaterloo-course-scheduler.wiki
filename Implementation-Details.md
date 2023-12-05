## Data Flow

- A typical data flow example in our application:
  - **User Interaction**: The user selects a course in the frontend.
  - **Request to Server**: The frontend sends a request to the server with the selected course details.
  - **Server Processing**: The server parses the course code and category, then sends a request to the database.
  - **Database Fetching**: After fetching data from the database, the response is sent back not directly to the frontend but stored in the cache.
  - **Server Response**: The server sends a response to the frontend, indicating that the request has been processed.
  - **Cache Storage**: The data fetched from the database is stored in the cache.
  - **Algorithm Processing**: When the user triggers an action like generating a schedule, the backend algorithm accesses this data from the cache.
  - **Final Display**: The algorithm calculates and sends the result back to the frontend, where it undergoes data conversion and is finally displayed to the user.


## Client application
The client desktop application follows platform conventions. 
- Supports text selection, copy-paste on schedules.
- Supports hot-key [Enter] for sign-in.
- Supports resize/fullscreen windows with minimum screen size restriction.
- Saves custom theme preference to local file storage.

## Web service
- [APIs](https://git.uwaterloo.ca/q258wu/pplegend-project/-/wikis/APIs)
- Leveraging Google Cloud Database to minimize setup overhead and computational demands on user devices, paving the way for seamless integration with mobile platforms.
- Utilizing Google Cloud Services to handle HTTPS requests, streamlining operations and enhancing responsiveness for the same purpose.

## Database
say something about sql

## Scheduling Algorithms

[Schedule Algo Design](https://git.uwaterloo.ca/q258wu/pplegend-project/-/wikis/Schedule-Algo-Design)
