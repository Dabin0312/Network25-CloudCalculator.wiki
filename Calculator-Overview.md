Welcome to the Network25-CloudCalculator wiki!

# Network25-CloudCalculator

### Overview
A client-server calculator implemented in Java using socket programming.  
Supports multiple clients through a thread pool and performs basic arithmetic operations.

### Architecture
- **Server.java:** Handles incoming client connections and executes commands.
- **Client.java:** Connects to the server and sends calculation requests.
- **ConfigReader.java:** Loads server info from `server_info.dat`.

### Example
Client → ADD 5 10
Server → RESULT 15


### Author
Dabin0312 (Gachon University, AI Major)
