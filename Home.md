I've revised the document to eliminate redundancy and ensure clarity. Here's a streamlined version:

---

### **Containerizing a Flask and Machine Learning Application with Docker**

---

## **1. Setting Up the Docker Environment**

### **1.1 Account Registration**
- **Docker Hub:** Registered an account under [mohamaduriyas](https://hub.docker.com/) for accessing and storing Docker images.
- **LinkedIn:** Created a LinkedIn profile ([mohamaduriyas](https://www.linkedin.com/in/mohamadu-riyas/)) to build professional connections.

### **1.2 Installing Docker Desktop**
- Installed Docker Desktop on the local machine for container management.

   ![Docker Installation](https://github.com/user-attachments/assets/0635e8dc-e0a1-4774-99eb-f1e3e6e7e8ba)

### **1.3 Python Installation**
- Installed Python 3.12.5 for Flask and machine learning libraries.
- Verified installation with:
  ```bash
  python --version
  ```

### **1.4 Core Docker Commands**
- **Verify Installation:**
  ```bash
  docker --version
  ```
  ![Docker Version](https://github.com/user-attachments/assets/026d262c-782e-4478-b7f5-000ba2c1e8b7)

- **Check System Information:**
  ```bash
  docker info
  ```
  ![Docker System Info](https://github.com/user-attachments/assets/c0c85656-4912-4caf-aaec-76bbd7819a7f)

- **Access Help:**
  ```bash
  docker --help
  ```
  ![Docker Help](https://github.com/user-attachments/assets/d16ac480-fc98-46db-8c4e-3e9e67a0fed6)

- **Basic Operations:**
  - **Run a Container:**
    ```bash
    docker run -itd nginx
    ```
  - **Stop a Container:**
    ```bash
    docker stop <container_id>
    ```
  - **Restart a Container:**
    ```bash
    docker restart <container_id>
    ```

- **Image Management:**
  - **List Images:**
    ```bash
    docker images
    ```
  - **Download an Image:**
    ```bash
    docker pull nginx
    ```
  - **Push an Image:**
    ```bash
    docker push <username>/<image_name>
    ```
  - **Build an Image:**
    ```bash
    docker build -t <username>/<image_name> .
    ```

- **Container Monitoring:**
  - **List Active Containers:**
    ```bash
    docker ps
    ```
  - **View All Containers:**
    ```bash
    docker ps -a
    ```
  - **View Logs:**
    ```bash
    docker logs <container_id>
    ```

### **1.5 Essential Docker CLI Commands**
- **System Overview:**
  ```bash
  docker --version
  docker info
  ```

- **Docker Hub Authentication:**
  ```bash
  docker login
  docker logout
  ```

- **Image Management:**
  ```bash
  docker search nginx
  docker images
  docker pull nginx
  docker rmi <image_name>
  docker push <username>/<image_name>
  docker inspect <username>/<image_name>
  docker history <image_name>
  ```

- **Container Operations:**
  ```bash
  docker ps
  docker ps -a
  docker stop <container_id>
  docker restart <container_id>
  docker run -itd -p 5000:5000 nginx
  docker exec -it <container_id> /bin/bash
  docker rename <old_name> <new_name>
  ```

- **Inspection and Logs:**
  ```bash
  docker logs <container_id>
  docker inspect <container_id>
  ```

- **Export and Import:**
  ```bash
  docker save -o nginx.tar nginx
  docker load -i nginx.tar
  ```

- **Networking:**
  ```bash
  docker network connect <network_name> <container_name>
  docker network disconnect <network_name> <container_name>
  ```

- **Cleanup:**
  ```bash
  docker rm <container_id>
  docker container prune
  ```

---

### **2. Setting Up the Flask Application**

---

#### **2.1 Developing the Flask App**
- Created a basic Flask application to display "Hello, World!" for testing purposes.

  ![Flask Hello World](https://github.com/user-attachments/assets/2447a761-795d-46d4-b3cb-c2dec6c1a149)

#### **2.2 Running the Flask Application**
- Executed the Flask application using:

  ```bash
  python hello-world.py
  ```

  ![Running Flask App](https://github.com/user-attachments/assets/d13ad039-2e39-464b-91c9-dfd892b1e45c)
  ![Flask in Browser](https://github.com/user-attachments/assets/3b3a8e66-25bf-4e96-b80e-e8cc56322052)
  ![Flask Output](https://github.com/user-attachments/assets/ca4264a8-c4b2-4dbc-9ef7-505de56f5082)

---

### **3. Dockerizing the Flask Application**

---

#### **3.1 Writing a Dockerfile**
- Created a Dockerfile to package the Flask application into a Docker image.

  ![Dockerfile Example](https://github.com/user-attachments/assets/59b79608-94cf-41b2-a7d1-b57f168d0485)

#### **3.2 Building the Docker Image**
- Built the Docker image with:

  ```bash
  docker build -t mohamaduriyas/my-flask-app .
  ```

  ![Building Docker Image](https://github.com/user-attachments/assets/ac12394d-b313-45d5-8be7-a538e30122e6)

#### **3.3 Verifying the Image**
- Verified that the Docker image was successfully pushed to [Docker Hub](https://hub.docker.com/).

#### **3.4 Running the Docker Container**
- Launched the Docker container and mapped it to port 5000:

  ```bash
  docker run -p 5000:5000 mohamaduriyas/my-flask-app
  ```

- Access the application at `http://localhost:5000/`.

#### **3.5 Pulling and Running an Image**
- Pulled and ran an image from Docker Hub:

  ```bash
  docker pull hanish1103k/hello-world
  docker run -p 5000:5000 hanish1103k/hello-world
  ```

- Pushed the image back to Docker Hub:

  ```bash
  docker push mohamaduriyas/hello-world
  ```

  ![Docker Pull](https://github.com/user-attachments/assets/87fdc4a9-d22f-48ee-859e-39443fb453e0)
  ![Running Docker Container](https://github.com/user-attachments/assets/ca053f32-b397-4373-91cb-8d207ccfa42d)
  ![Docker Hub Verification](https://github.com/user-attachments/assets/ef4c7dd1-3b9f-4bf2-abd1-c1baad948045)

---

### **4. Dockerizing the Machine Learning Model**

---

#### **4.1 Machine Learning Application Setup**
- Developed a script to train a Random Forest classifier on the Iris dataset and saved the model for deployment.

---

#### **4.2 Creating a Dockerfile for ML Application**
- Designed a Dockerfile to containerize the machine learning application.

  ![Dockerfile for ML Application](#)

---

#### **4.3 Building and Running the ML Docker Image**
- Built the Docker image with:

  ```bash
  docker build -t mohamaduriyas/ml-app .
  ```

  ![Building ML Docker Image](#)

- Ran the Docker container, ensuring successful model training and execution.

  ![Running ML Docker Container](#)

---

### **5. Docker Compose for Flask and Machine Learning Applications**

---

#### **5.1 Project Directory Structure**
- Organized the project with directories for the Flask application (`app`) and the machine learning application (`final`).

  ![Project Directory Structure](#)

---

#### **5.2 Creating the Docker Compose File**
- Developed a `docker-compose.yml` file to manage both containers.

  ![Docker Compose File](#)

---

#### **5.3 Running Containers with Docker Compose**
- Built and started both containers using Docker Compose:

  ```bash
  docker-compose up --build
  ```

  ![Docker Compose Up Command](#)

---

#### **5.4 Accessing the Applications**
- **Flask Application:** Available at `http://localhost:5000` with a custom route at `http://localhost:5000/getdetails`.
- **ML Application:** The model was trained and executed successfully within the container.

  ![Flask Application Running](#)
  ![Custom Route Test](#)
  ![ML Application Execution Result](#)

---

This revised version should be more concise and avoid repetition. Let me know if you need further adjustments!