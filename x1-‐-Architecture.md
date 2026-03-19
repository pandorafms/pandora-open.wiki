# Pandora Open 1.0 Architecture

Pandora Open 1.0 is a modular and scalable monitoring solution designed to provide complete visibility over network infrastructures, servers and applications. Its architecture is based on a flexible three-layer model that allows large volumes of data to be processed efficiently.

## 1. System Components

The technical architecture rests on three fundamental pillars that interact with each other:

### 1.1 Management Console (Presentation Layer)
Web interface developed in PHP. It is the control center where administrators and users interact with the system.
* **Functions:** Monitoring configuration, report visualization, event management, visual dashboard creation and user administration.
* **Technology:** Runs on standard web servers (Apache/Nginx) and requires PHP.

### 1.2 Pandora Open Server (Processing Layer)
The main engine of the system, developed in Perl. It is a multithreaded component capable of performing thousands of simultaneous checks.
* **Functions:** Execution of network tests (Polling), processing of data from agents, management of the alert engine and insertion of data into the database.
* **Internal servers:** Includes specialized modules such as the Network Server (ICMP/SNMP), Data Server (agent XML) and Recon Server (auto-discovery).

### 1.3 Database (Data Layer)
The central store where all the intelligence of the system resides.
* **Technology:** MySQL or MariaDB.
* **Content:** Stores configurations, historical module data, event logs and real-time agent states.

## 2. Monitoring Methodologies

Pandora Open allows combining different data collection strategies according to need:

### 2.1 Network Monitoring (Remote)
The server actively queries devices without the need to install additional software on the target.
* **Protocols:** ICMP (Ping), SNMP (v1, v2, v3), TCP, UDP and HTTP/HTTPS checks.
* **Application:** Ideal for network devices, load balancers, firewalls and external services.

### 2.2 Agent-Based Monitoring (Local)
Lightweight software agents are installed on operating systems (Linux, Windows, Unix, macOS).
* **Operation:** The agent executes commands or retrieves local system metrics, packages them into an XML file and sends them to the server.
* **Advantage:** Provides deep system visibility (processes, detailed disk usage, logs, application performance) even behind firewalls or in isolated networks.


## 3. The Tentacle Protocol

For communication between agents and the server, Pandora Open uses **Tentacle**, a file transfer protocol designed specifically for security and simplicity.

* **Default port:** 41121 (TCP).
* **Security:** Supports native SSL encryption and certificate-based authentication.
* **Flexibility:** Allows data to be sent through complex firewalls via proxies or tunnels, ensuring that the XML reaches the server intact.

## 4. Data and Information Flow

The lifecycle of a data point in Pandora Open follows this path:

1. **Collection:** The agent generates an XML file with the metrics or the server performs a remote check.
2. **Transfer:** The XML file reaches the server via Tentacle.
3. **Processing:** The Pandora server reads the XML, analyzes the data and checks whether alerts should be triggered based on the configured thresholds.
4. **Storage:** The server saves the results to the MySQL/MariaDB database.
5. **Visualization:** The web console queries the database to display updated charts and states to the user.


## 5. Scalability and Distributed Deployment

Pandora Open 1.0 is designed to grow according to infrastructure needs. Components can be separated onto different servers to increase performance:

* **Simple Model:** Console, Server and Database on a single machine.
* **Distributed Model:** A centralized database served by multiple Pandora Open servers located in different network segments, all managed from a single web console.

This modular structure allows the system to monitor environments ranging from a small office to complex data center environments.
