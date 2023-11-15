### Protocol Description:

1. **Server Initialization:**
    - The server runs on a specific port. The client initiates communication by connecting to that port.

2. **Communication Method:**
    - **Client → Server:**
        - The client connects to the server and sends a mathematical expression.
        - The expression consists of two operands and an operator. (Example: "2 + 3")
        - Typing 'q' will terminate the client.
        
    - **Server → Client:**
        - The server receives the expression and performs the calculation.
        - If the result is valid, it sends the result back to the client.
        - If there is an error or the expression is incorrect, it sends an appropriate error message to the client.
        
3. **Key Elements of the Protocol:**
    - **Communication between Server and Client:** Exchange of data using TCP/IP socket communication.
    - **Data Format:** Text-based data exchange.
    - **Expression Format:** Sending two operands and an operator as a string, separated by spaces.

4. **Error Handling:**
    - If the server encounters an invalid expression or calculation error, it sends an appropriate error message.
    - The client displays the result based on the response received from the server or shows an error message.
