# Week 1: Core Networking & Cloud Security Challenge

Welcome to my submission for Week 1 of the Networking Challenge! This repository serves as an all-in-one resource covering fundamental networking concepts, protocol mappings, hands-on AWS cloud security configurations, and essential troubleshooting commands applied to DevOps workflows.

---

## 1. Demystifying the OSI & TCP/IP Models

Network models define how data moves across a network from one device to another. The **OSI Model** is a conceptual 7-layer structure used for education and troubleshooting, while the **TCP/IP Model** is a practical 4-layer suite that powers the actual Internet today.

### Layer Correlation & Real-World Scenarios

| OSI Layer | TCP/IP Layer | Purpose / Function | Real-World DevOps Example |
| :--- | :--- | :--- | :--- |
| **7. Application** | **Application** | Human-computer interaction; where applications access network services. | **HTTP/HTTPS:** Your frontend React app fetching data from an API backend. |
| **6. Presentation** | **Application** | Data formatting, encryption, and compression (translates bytes to layout). | **SSL/TLS Encryption:** Encrypting user passwords in transit over HTTPS. |
| **5. Session** | **Application** | Establishes, manages, and terminates connections between applications. | **Sticky Sessions:** Ensuring a user stays connected to the same backend container during an authenticated session. |
| **4. Transport** | **Transport** | End-to-end data delivery; controls flow, sequencing, and reliability. | **TCP:** Used for data-critical tasks like pulling a Docker image from a registry without data corruption. |
| **3. Network** | **Internet** | Determines the physical path data takes (routing and logical IP addressing). | **VPC Routing:** Forwarding traffic between public subnets and private application databases via IP routing tables. |
| **2. Data Link** | **Network Interface** | Physical addressing (MAC addresses) and error checking across a single link. | **Docker Bridge Networking:** Assigning virtual MAC addresses to containers on the same host to allow intra-host communication. |
| **1. Physical** | **Network Interface** | Transmitting raw bitstreams over a physical medium (cables, radio waves). | **Fiber-Optic Cables:** Physical wiring connecting AWS server racks inside an Availability Zone data center. |

---

## 2. Protocols and Ports for DevOps Workflows

DevOps engineers configure infrastructure, manage firewalls, and expose applications daily. Understanding protocols and standard network ports is critical for deploying microservices securely.

*   **HTTP (Port 80):** Standard web traffic. Used internally behind reverse proxies or load balancers before traffic is upgraded to a secure channel.
*   **HTTPS (Port 443):** Secure web traffic encrypted with SSL/TLS. Essential for securing any public-facing SaaS application, API gateway, or website.
*   **SSH (Port 22):** Secure Shell. Used to remotely connect to Linux servers (like AWS EC2 instances) to deploy agents, debug environments, or run CI/CD runners.
*   **FTP (Port 21):** File Transfer Protocol. Traditionally used for moving files, though largely replaced in modern DevOps by more secure variants like SFTP (ran over SSH on Port 22) or object storage APIs (AWS S3).
*   **DNS (Port 53):** Domain Name System. Translates human-readable domain names (e.g., `api.mycompany.com`) into machine-friendly IP addresses. Critical for setting up custom domains and service discovery in microservice architectures.

---

## 3. Step-by-Step Guide: Configuring AWS EC2 Security Groups

An **AWS Security Group** acts as a virtual firewall for your EC2 instances to control inbound and outbound traffic. It is **stateful**, meaning if an inbound request is permitted, the outbound response is automatically allowed, regardless of outbound rules.

### How to Create and Configure a Security Group

[ Internet ] ---> ( Port 22 / My IP )  ---> [ Security Group ] ---> [ EC2 Instance ]
---> ( Port 443 / Anywhere )

#### Step 1: Create the Security Group
1. Open the **AWS Management Console** and navigate to the **EC2 Dashboard**.
2. In the left navigation pane under **Network & Security**, click **Security Groups**.
3. Click the **Create security group** button.
4. Provide a clear name (e.g., `web-prod-sg`) and a helpful description. Select your target **VPC**.

#### Step 2: Configure Inbound Rules (Least Privilege Principle)
Inbound rules define what traffic can reach your instance. Add the following rules for a standard web application server:
*   **Rule 1 (SSH Access):** 
    *   **Type:** SSH | **Port:** 22
    *   **Source:** Change from *Anywhere-IPv4* to **My IP**. *Crucial DevOps Tip: Never leave port 22 open to `0.0.0.0/0` to prevent brute-force attacks.*
*   **Rule 2 (Web Traffic):** 
    *   **Type:** HTTPS | **Port:** 443
    *   **Source:** **Anywhere-IPv4 (`0.0.0.0/0`)** to allow users worldwide to access your web application.

#### Step 3: Configure Outbound Rules
*   By default, AWS populates a single rule allowing **All Traffic** to go out to **Anywhere (`0.0.0.0/0`)**. Leave this as-is so your instance can securely fetch package updates, pull Docker images, and communicate with external APIs.

#### Step 4: Associate with your EC2 Instance
1. Go to your **EC2 Instances** dashboard, select your instance.
2. Click **Actions** > **Security** > **Change security groups**.
3. Select your newly created `web-prod-sg`, click **Add security group**, and save changes.

---

## 4. Hands-On Networking Commands Cheat Sheet

As a DevOps engineer, diagnosing communication errors between microservices is a daily task. Use this quick reference cheat sheet for standard network diagnostics:

### `ping`
*   **Purpose:** Verifies network-level connectivity to an IP address or domain name using ICMP echo requests.
*   **DevOps Scenario:** Testing if a backend database container is reachable from your application container.
*   **Usage:**
    ```bash
    ping google.com
    ```

### `traceroute` (Linux/Mac) or `tracert` (Windows)
*   **Purpose:** Displays the exact path (hop-by-hop) that a packet takes across routers to reach its destination.
*   **DevOps Scenario:** Finding exactly which router or gateway is dropping packets when a connection to an external api fails.
*   **Usage:**
    ```bash
    traceroute api.github.com
    ```
### `netstat`
*   **Purpose:** Displays active network connections, routing tables, and interface statistics.
*   **DevOps Scenario:** Checking if your web server process (like Nginx or Node.js) is successfully listening on Port 8080.
*   **Usage:**
    ```bash
    # Lists all listening ports along with PID and process names
    netstat -tuln
    ```

### `curl`
*   **Purpose:** Transfers data to or from a server using various network protocols (HTTP, HTTPS, etc.).
*   **DevOps Scenario:** Verifying if a microservice is returning a healthy `200 OK` status from inside a Linux cluster environment.
*   **Usage:**
    ```bash
    # Fetch HTTP headers from an endpoint to verify status codes
    curl -I [https://api.myproject.local/health](https://api.myproject.local/health)
    ```

### `dig` / `nslookup`
*   **Purpose:** Performs domain name lookups and queries DNS records directly from name servers.
*   **DevOps Scenario:** Checking if a newly configured AWS Route 53 record has fully propagated across the internet.
*   **Usage:**
    ```bash
    # Lookup the A record of a domain
    dig app.domain.com
    ```

