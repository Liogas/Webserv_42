# 🌐 Webserv

> A high-performance HTTP/1.1 web server built from scratch in C++98, inspired by Nginx, handling multiple clients with non-blocking I/O.

Developed as part of the 42 curriculum, this project explores the inner workings of web servers, from low-level socket management to HTTP request parsing and response generation.

---

## 🚀 Overview

Webserv is a custom HTTP server capable of handling multiple client connections concurrently, serving static content, and executing dynamic scripts via CGI.

The goal is not just to serve web pages, but to understand how the web actually works under the hood:

* how browsers communicate with servers
* how requests are parsed and processed
* how responses are built and sent back over TCP

This project is heavily inspired by real-world servers like Nginx and focuses on performance, scalability, and correctness.

---

## ✨ Features

* 🌐 HTTP/1.1 compliant server
* ⚡ Non-blocking I/O with `select()` (or equivalent)
* 🔁 Handles multiple clients simultaneously
* 📄 Serves static websites (HTML, CSS, JS)
* 📤 Supports HTTP methods: GET, POST, DELETE ()
* ⚙️ Configurable server (similar to Nginx config)
* 🔌 CGI support for dynamic content (Python, Bash)
* 📂 File uploads & request body handling
* 🧠 Custom request parsing & response building

---

## 🛠️ Tech Stack

* Language: C++98
* Networking: Sockets, TCP/IP
* I/O Multiplexing: `select()` / non-blocking I/O
* Protocol: HTTP/1.1
* Environment: Linux / Unix
* Tools: Makefile, Valgrind, gdb

---

## 🧠 Challenges & Learnings

This project required solving complex low-level problems:

* **Non-blocking architecture**: handling multiple clients without freezing the server using I/O multiplexing ()
* **HTTP protocol parsing**: interpreting raw HTTP requests and building valid responses
* **Socket management**: handling connections, data streams, and client lifecycle
* **Configuration parsing**: replicating Nginx-like configuration behavior
* **CGI execution**: interfacing with external programs to generate dynamic content
* **Performance & stability**: ensuring the server remains responsive under load

Building a web server from scratch provided a deep understanding of how modern web infrastructure actually works.

---

## ⚙️ Installation

```bash
git clone https://github.com/Liogas/Webserv_42.git
cd Webserv_42
make
./webserv [config_file]
```

Then open your browser:

```
http://localhost:8080
```

---

## 🧪 Example

```bash
# Start server
./webserv config.conf

# Access in browser
http://localhost:8080

# Example request
curl -X POST http://localhost:8080/upload
```

---

## 🏗️ Architecture

The project is structured around several core components:

* **Server Core** → manages sockets and client connections
* **Request Parser** → interprets incoming HTTP requests
* **Response Builder** → generates valid HTTP responses
* **Configuration System** → controls server behavior
* **CGI Module** → executes external scripts

---

## 👤 My Contribution

* Designed and implemented core server architecture
* Developed HTTP request parsing and validation
* Implemented non-blocking I/O and client handling
* Built configuration system inspired by Nginx
* Ensured performance, stability, and memory safety

---

## 🏁 Final Note

Webserv is a deep dive into network programming and system-level development.

It demonstrates strong understanding of:

* HTTP protocol
* TCP/IP networking
* concurrent server design
* low-level C++ programming

This project represents a major step toward mastering how real-world web servers operate behind the scenes.
