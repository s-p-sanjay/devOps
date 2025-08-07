
This is a simple static website that displays a "Hello from XOps" message. The project is containerized using Docker and runs in local machine.
 
---
 
## Steps to Run
 
### 1. Clone the Repository
 
### 2. Build the Docker Image
 
 --> docker build -t xops_1 .
 
### 3. Run the Docker Image
 
 --> docker run -p 8080:80 xops_1