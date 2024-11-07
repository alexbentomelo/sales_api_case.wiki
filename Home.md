# Sales and Claims API Modernization

## Overview
This document outlines the proposed architecture for modernizing the Sales and Claims API, transitioning it to a microservices-based architecture in a hybrid environment (cloud and on-premise). The solution focuses on scalability, high availability, and security, integrating modern architectural patterns like CQRS, asynchronous services, and observability.

## 1. Architectural Goals
- **Scalability and High Availability**: Ensure the system can handle increased load while maintaining performance and uptime.
- **Security**: Implement strict security protocols using mTLS and VPN/Direct Connect for cloud-to-on-premise communication.
- **Observability**: Integrate comprehensive monitoring and logging solutions.
- **CQRS Pattern**: Separate read and write operations to optimize performance and scalability.
- **Hybrid Architecture**: Maintain data consistency between cloud and on-premise components.

## 2. Solution Components

### 2.1. Cloud Environment
- **CDN (CloudFront)**: Manages global distribution of traffic and provides DDoS protection.
- **API Gateway (Cloud)**: The main entry point for external partners, applying traffic management, security policies, and load balancing.
- **Firewall**: Filters incoming traffic and provides an additional security layer.
- **VPC (Virtual Private Cloud)**: Hosts the Kubernetes Cluster, isolating services from public access.
- **Kubernetes Cluster**:
  - **Service: Sales (Command Service)**: Manages insurance policy sales and synchronizes data with on-premise systems.
  - **Service: Post-Sales (Query Service)**: Handles read operations for retrieving policy information.
  - **Service: Payment (Command Service)**: Processes payments by securely communicating with the External Payment Provider.
- **Observability Tools**:
  - **Prometheus and Grafana**: Collect and visualize metrics for real-time system monitoring.
  - **OpenTelemetry and ELK Stack**: Aggregate and visualize logs for detailed system analysis.

### 2.2. On-Premise Environment
- **API Gateway (On-Premise)**: Routes incoming requests from cloud services to on-premise services.
- **Service: Claims (Command Service)**: Processes claims and handles sensitive data stored on-premise.
- **Notification Consumer Service**: Subscribes to the Message Broker to process asynchronous event notifications.
- **Policy Synchronizer**: Synchronizes policy data between the on-premise database and the cloud.

## 3. Security Architecture
- **VPN/Direct Connect**: Provides an encrypted tunnel for secure communication between the cloud and on-premise environments.
- **mTLS (Mutual TLS)**: Adds an extra layer of authentication, ensuring that both cloud and on-premise services verify each other's identity.
- **Firewall Rules**: Implement strict allowlists to control traffic between the API Gateway (Cloud) and on-premise services.
- **API Security**: Each service enforces authentication and authorization protocols.

## 4. Communication Flows

### 4.1. User Request Flow
1. Partner sends a request to the **CDN (CloudFront)**.
2. The **CDN** forwards the request to the **API Gateway (Cloud)**.
3. The **API Gateway (Cloud)** routes the request to the appropriate service in the **Kubernetes Cluster**.
4. If the service needs to interact with on-premise data, the request goes through the **VPN/Direct Connect** tunnel with **mTLS** verification.
5. The **API Gateway (On-Premise)** routes the request to the respective on-premise service (e.g., **Service: Claims**).

### 4.2. Payment Processing Flow
1. **Service: Payment** processes the payment request.
2. It securely communicates with the **External Payment Provider** via a TLS/SSL-encrypted connection.
3. The response is handled and logged for observability.

### 4.3. Data Synchronization Flow
1. **Service: Sales** sends policy data updates to the **Policy Synchronizer**.
2. The **Policy Synchronizer** replicates the updates to the on-premise **Service: Claims** or database as needed.

### 4.4. Event Notification Flow
1. **Service: Sales** publishes an event to the **Message Broker**.
2. The **Notification Consumer Service** in the on-premise environment subscribes to and processes the event.
3. The event is passed securely through the **VPN/Direct Connect** tunnel.

## 5. Observability and Monitoring
- **Prometheus**: Collects system metrics from all cloud services.
- **Grafana**: Visualizes metrics for real-time health monitoring.
- **OpenTelemetry** integrates with the **ELK Stack** to collect logs from both cloud and on-premise services, ensuring end-to-end observability.

## 6. CQRS Implementation

### Command Services:
- **Service: Sales**: Manages write operations (e.g., creating policies).
- **Service: Payment**: Processes financial transactions.
- **Service: Claims**: Handles claims processing and data updates on-premise.

### Query Services:
- **Service: Post-Sales**: Reads policy data without modifying it, providing optimized read performance.

## 7. Network and Connectivity Details
- **VPN/Direct Connect** ensures that all traffic between cloud and on-premise is secure and encrypted.
- **mTLS** provides mutual authentication, adding a layer of security beyond the **VPN/Direct Connect** tunnel.

## 8. Security Measures
- **Data Encryption**: All sensitive data is encrypted in transit and at rest.
- **Authentication**: mTLS for mutual trust between cloud and on-premise services.
- **API Key Management**: Secure API keys for each service interaction.
- **Firewall Configurations**: Allow only necessary traffic between the cloud and on-premise components.

## 9. Advantages of the Proposed Architecture
- **Improved Scalability**: Microservices architecture allows independent scaling of services.
- **Enhanced Security**: mTLS and VPN/Direct Connect ensure a secure hybrid environment.
- **Increased Reliability**: The event-driven approach with a **Message Broker** provides resilience.
- **Better Observability**: **Prometheus**, **Grafana**, and the **ELK Stack** provide full visibility into the system's health and performance.

## 10. Potential Challenges and Mitigations
- **Latency**: Secure tunneling through **VPN/Direct Connect** may introduce slight latency. This can be mitigated by optimizing network routes and ensuring low-latency connections.
- **Data Synchronization**: Keeping policies synchronized between cloud and on-premise may require robust monitoring and conflict resolution strategies.


