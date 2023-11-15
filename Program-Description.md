### Server Code (Server.java)
This code creates a server to accept client connections and calculate received arithmetic expressions.

- **Server class**: This contains the main method. It creates a server socket and handles client requests using a thread pool.
- **ClientHandler class**: This Runnable class manages communication with clients. It receives arithmetic expressions from clients, calculates them, and returns the result.

### Client Code (Client.java)
This code reads the server's address and port from user input. It connects to the server, sends arithmetic expressions based on user input, and displays the server's response.

- **Client class**: This contains the main method. It establishes a connection with the server, sends arithmetic expressions based on user input, and handles the server's response.

These code snippets demonstrate a simple client-server model. The client sends arithmetic operations to the server, which then computes the result and sends it back. The server utilizes a thread pool to handle multiple client requests concurrently.
