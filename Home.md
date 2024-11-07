<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modernized Sales and Claims API Documentation</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 20px;
            background-color: #f4f4f4;
        }
        h1, h2, h3 {
            color: #333;
        }
        pre {
            background-color: #333;
            color: #f4f4f4;
            padding: 10px;
            overflow: auto;
        }
        code {
            background-color: #e8e8e8;
            padding: 2px 4px;
            border-radius: 4px;
        }
        .diagram {
            margin: 20px 0;
        }
    </style>
</head>
<body>
    <h1>Modernized Sales and Claims API Documentation</h1>

    <h2>Overview</h2>
    <p>This documentation provides an in-depth explanation of the new microservices-based architecture for the Sales and Claims API. This modernization project transitions the system from a monolithic on-premise structure to a scalable, secure, and efficient hybrid cloud environment. The architecture incorporates modern design principles such as <strong>CQRS</strong>, <strong>asynchronous communication</strong>, and comprehensive <strong>observability</strong>.</p>

    <h2>Architecture Highlights</h2>
    <ul>
        <li><strong>Microservices Architecture</strong>: Independent, scalable, and resilient services.</li>
        <li><strong>Hybrid Environment</strong>: Combines cloud-hosted services with secure on-premise systems.</li>
        <li><strong>CQRS Pattern</strong>: Separates read and write operations to improve performance.</li>
        <li><strong>Security</strong>: Strengthened through <strong>VPN/Direct Connect</strong>, <strong>mTLS</strong>, and <strong>firewall configurations</strong>.</li>
        <li><strong>Observability</strong>: Leveraged using <strong>Prometheus</strong>, <strong>Grafana</strong>, <strong>OpenTelemetry</strong>, and <strong>ELK Stack</strong>.</li>
    </ul>

    <h2>Sequence Diagrams</h2>

    <h3>1. User Request for Policy Information (Read Operation)</h3>
    <div class="diagram">
        <pre>
@startuml
actor Partner
Partner -> "CDN (CloudFront)": Sends policy query request
"CDN (CloudFront)" -> "API Gateway (Cloud)": Forwards request
"API Gateway (Cloud)" -> "Service: Post-Sales": Sends query request
"Service: Post-Sales" -> "Database: Policies (Cloud)": Retrieves policy data
"Database: Policies (Cloud)" --> "Service: Post-Sales": Returns policy data
"Service: Post-Sales" --> "API Gateway (Cloud)": Returns policy response
"API Gateway (Cloud)" --> "CDN (CloudFront)": Forwards response
"CDN (CloudFront)" --> Partner: Returns policy data
@enduml
        </pre>
    </div>

    <h3>2. Policy Update with Data Synchronization (Write Operation)</h3>
    <div class="diagram">
        <pre>
@startuml
actor Partner
Partner -> "CDN (CloudFront)": Sends policy update request
"CDN (CloudFront)" -> "API Gateway (Cloud)": Forwards request
"API Gateway (Cloud)" -> "Service: Sales": Sends command for policy update
"Service: Sales" -> "Database: Policies (Cloud)": Writes updated policy data
"Service: Sales" -> "Policy Synchronizer": Initiates policy synchronization
"Policy Synchronizer" -> "VPN/Direct Connect": Sends data through secure channel
"VPN/Direct Connect" -> "API Gateway (On-Premise)": Passes request
"API Gateway (On-Premise)" -> "Service: Claims": Forwards policy data for synchronization
"Service: Claims" -> "Database: Claims (On-Premise)": Updates policy data
@enduml
        </pre>
    </div>

    <h3>3. Payment Processing</h3>
    <div class="diagram">
        <pre>
@startuml
actor Partner
Partner -> "CDN (CloudFront)": Sends payment request
"CDN (CloudFront)" -> "API Gateway (Cloud)": Forwards request
"API Gateway (Cloud)" -> "Service: Payment": Processes payment request
"Service: Payment" -> "External Payment Provider": Sends secure payment request
"External Payment Provider" --> "Service: Payment": Returns payment response
"Service: Payment" --> "API Gateway (Cloud)": Sends payment result
"API Gateway (Cloud)" --> "CDN (CloudFront)": Forwards response
"CDN (CloudFront)" --> Partner: Returns payment result
@enduml
        </pre>
    </div>

    <h3>4. Event Notification to On-Premise</h3>
    <div class="diagram">
        <pre>
@startuml
"Service: Sales" -> "Message Broker": Publishes event
"Message Broker" -> "VPN/Direct Connect": Sends event through secure channel
"VPN/Direct Connect" -> "Notification Consumer Service (On-Premise)": Receives event
"Notification Consumer Service (On-Premise)" -> "Service: Claims": Processes event data
@enduml
        </pre>
    </div>

    <h2>Performance Improvements</h2>
    <ul>
        <li><strong>Microservices Architecture</strong>: Reduces bottlenecks and distributes the load more effectively.</li>
        <li><strong>CQRS Pattern</strong>: Separates read and write workloads, improving response times and resource efficiency.</li>
        <li><strong>Asynchronous Communication</strong>: Decreases wait times and allows services to operate independently.</li>
        <li><strong>Caching</strong>: Utilizes in-memory caches like Redis to reduce database load and improve data retrieval speed.</li>
        <li><strong>Optimized Database Access</strong>: Separate read and write databases enhance concurrency and performance.</li>
    </ul>

    <h2>Scalability Enhancements</h2>
    <ul>
        <li><strong>Auto-Scaling</strong>: The Kubernetes cluster supports dynamic scaling based on load.</li>
        <li><strong>Service Independence</strong>: Microservices scale individually, enabling targeted resource allocation.</li>
        <li><strong>Load Balancing</strong>: Ensures even distribution of traffic across services using <strong>CDN (CloudFront)</strong> and <strong>API Gateway</strong>.</li>
    </ul>

    <h2>Security Measures</h2>
    <ul>
        <li><strong>VPN/Direct Connect</strong>: Provides secure, high-bandwidth connectivity between cloud and on-premise systems.</li>
        <li><strong>mTLS (Mutual TLS)</strong>: Enforces mutual authentication for data exchanges.</li>
        <li><strong>Firewall Rules</strong>: Controls and filters incoming/outgoing traffic for enhanced security.</li>
        <li><strong>Secure API Communication</strong>: Encrypted service-to-service interactions maintain data confidentiality and integrity.</li>
    </ul>

    <h2>Observability and Monitoring</h2>
    <ul>
        <li><strong>Prometheus</strong>: Collects real-time metrics for proactive monitoring.</li>
        <li><strong>Grafana</strong>: Visualizes data, providing an overview of system health and performance.</li>
        <li><strong>OpenTelemetry and ELK Stack</strong>: Centralized logging and tracing for faster troubleshooting and in-depth system analysis.</li>
    </ul>

    <h2>Benefits of the Modernized Architecture</h2>
    <ul>
        <li><strong>High Performance</strong>: Separation of services and optimized resource usage ensures efficient processing.</li>
        <li><strong>Scalability</strong>: The system can scale to handle increased traffic and demand effectively.</li>
        <li><strong>Enhanced Security</strong>: Multiple layers of protection, including encrypted communications and mutual authentication.</li>
        <li><strong>Improved Observability</strong>: Advanced monitoring tools provide full visibility into operations and performance.</li>
    </ul>

    <h2>Conclusion</h2>
    <p>The modernized architecture offers significant advantages over the previous monolithic setup. With enhanced performance, scalability, and security, this architecture is built to handle the current needs and future growth of the Sales and Claims API system.</p>

</body>
</html>

