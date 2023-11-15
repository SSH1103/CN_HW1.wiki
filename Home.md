# Welcome to the CN_HW1 wiki!

### Detailed Explanation of the Java Code

A simple calculator application is implemented using the client-server model. The client connects to the server and the server receives the formula to calculate it and returns the result to the client. The code adds the part that reads the server information from the file.

1. **Read Server Information**:
    * Reads the server's IP address and port number from the file server_info.dat.
    * Reads the file content as a byte array and converts it into a string.
2. **Connect to the Server and Communicate**:
    * Establishes a connection to the server using a socket and sets up input and output streams for communication.
    * Allows the user to input mathematical expressions, sends them to the server, and receives the results.
    * If the user inputs "bye," the program sends a termination message to the server and closes the connection.
3. **Program Termination and Resource Release**:
    * Releases resources that are no longer needed and terminates the program.

### Summary of the Java Code

This code reads server information from a file, connects to the server, allows the user to input mathematical expressions, sends them to the server, receives the results, and terminates the connection when the user inputs "bye." The code includes error handling and resource cleanup.

