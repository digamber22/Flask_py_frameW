# Introduction To Flask Web Framework

**Topic:** Basics and Introduction to Flask  

## 1. What is Flask?
Flask is a highly popular **Web Application Framework** written in Python. It is widely favored by Python developers for building robust and scalable applications.

### Key Use Cases:
- **Web Applications:** Building standard web-based applications and frontends.
- **Web APIs:** Creating APIs to serve data and communicate between services.
- **Machine Learning Applications:** Deploying end-to-end machine learning and data science projects to the web.

## 2. History & Creator
- **Developer:** Flask was developed by **Armin** (Armin Ronacher).
- **Organization:** He leads an international group of Python enthusiasts known as **Pocoo**.
- **Pocoo Projects:** Both of Flask's core dependencies (WSGI and Jinja2) are maintained as Pocoo projects.

## 3. Core Concepts Behind Flask
Flask is built upon two major foundational technologies: **WSGI** and the **Jinja2 Template Engine**.

### A. WSGI (Web Server Gateway Interface)
**WSGI** is a standard or protocol that facilitates communication between a traditional web server and a Python web application.

- **Why is it needed?**
  When you host a web application, it lives on a Web Server (like Apache or IIS). When clients request a webpage, the server receives the HTTP request but doesn't natively know how to process Python application logic. 
- **The Request Flow:**
  1. A user (client) sends an **HTTP request** from their browser.
  2. The request reaches the **Web Server**.
  3. **WSGI** acts as the interface/protocol bridging the Web Server and the Flask Web Application.
  4. The application processes the request (via callable Python functions/APIs).
  5. The response travels back through WSGI to the server, and finally to the user's screen.

### B. Jinja2 Template Engine
**Jinja2** is a popular web templating system for Python used heavily by Flask.

- **Core Functionality:** It dynamically combines a standard web template (like an HTML file) with a **data source** to **render dynamic web pages**.
- **Example Scenario (Machine Learning Integration):**
  - **Goal:** A web app that classifies an uploaded image as a cat or dog.
  - **Process:** The user uploads an image via the web interface. The Flask application takes the image and queries a data source (in this case, a trained ML model saved as a `.pickle` or `.h5` file).
  - **Dynamic Rendering:** Jinja2 takes the prediction response from the ML model and dynamically injects it into the web template, generating an output page tailored specifically to the user's action.
- **Other Data Sources:** The data source isn't limited to models; it can also be a relational SQL database, a NoSQL database like MongoDB, or external APIs.

## 4. Conclusion & Next Steps
- Flask serves as a powerful, flexible tool to bridge complex Python backends (like Machine Learning models) with interactive web frontends.
- **Next in the series:** Practical implementation of a basic Flask application using VS Code.
