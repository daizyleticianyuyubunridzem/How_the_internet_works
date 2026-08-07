# The Complete Lifecycle of a Browser Request to `https://example.com`


## 1. DNS Lookup (Domain Name System)

Computers communicate over IP networks using numeric IP addresses (e.g., `93.184.216.34` for IPv4 or an IPv6 address), but humans use domain names. The DNS lookup translates `example.com` into an IP address through a multi-tiered resolution process:

[Browser] 
   ↓ (1. Browser Cache) 
   ↓ (2. OS / Hosts File Cache)
   ↓ (3. Router / Local DNS Cache)
   ↓ (4. Recursive Resolver / ISP or Public DNS like 8.8.8.8)
         ├── (5. Root Name Servers [.])
         ├── (6. TLD Name Servers [.com])
         └── (7. Authoritative Name Servers [example.com])


1. **Browser Cache Check:** The browser checks its internal DNS cache to see if it has resolved `example.com` recently. If found and not expired, the IP address is returned instantly.
2. **OS Cache and Hosts File:** If not in the browser cache, the browser queries the operating system's DNS cache via a system call. It also checks local configuration files (e.g., `/etc/hosts` on Unix/macOS or `C:\Windows\System32\drivers\etc\hosts` on Windows).
3. **Router / Local Network Cache:** If still unresolved, the request goes to the local network router, which often maintains its own DNS cache.
4. **Recursive Resolver:** If local caches miss, the query is sent to a **Recursive Resolver** (typically managed by the Internet Service Provider or a public DNS provider like Cloudflare `1.1.1.1` or Google `8.8.8.8`).
5. **Root Name Servers (`.`):** The recursive resolver queries one of the 13 global root name servers. The root server inspects the `.com` TLD and refers the resolver to the **TLD Name Servers** for `.com`.
6. **TLD Name Servers (`.com`):** The TLD server responds with the IP addresses of the **Authoritative Name Servers** responsible for `example.com`.
7. **Authoritative Name Servers (`example.com`):** The recursive resolver queries the authoritative name server for `example.com`, which returns the exact IP address (e.g., `93.184.216.34`).
8. **Caching:** The recursive resolver caches this record according to its TTL (Time-To-Live) and returns the IP address to the client operating system and browser.



## 2. TCP Connection Establishment (3-Way Handshake)

With the target IP address acquired and the HTTPS port (`443`) identified, the browser initiates a Transmission Control Protocol (TCP) connection. TCP guarantees reliable, ordered delivery of data.

Client (Browser)                           Server (example.com)
      |                                           |
      | ----------- [1. SYN] -------------------> |
      | <---------- [2. SYN-ACK] ---------------- |
      | ----------- [3. ACK] -------------------->|
      |                                           |
      |    TCP Connection Established             |

1. **Step 1 (SYN):** The client sends a TCP segment with the `SYN` (synchronize) flag set, along with an initial sequence number (`seq = x`) and supported TCP options.
2. **Step 2 (SYN-ACK):** The server receives the `SYN`, acknowledges it by sending a segment with both `SYN` and `ACK` flags set, incrementing the acknowledgment number (`ack = x + 1`), and picking its own initial sequence number (`seq = y`).
3. **Step 3 (ACK):** The client receives the `SYN-ACK` and sends an `ACK` packet back to the server (`ack = y + 1`, `seq = x + 1`). 

At this point, the reliable TCP socket connection is fully established.


## 3. TLS Handshake (Securing the Connection)

Because the URL uses `https://`, the browser and server must establish a secure, encrypted tunnel using Transport Layer Security (TLS 1.3 is the modern standard) before any HTTP data can be transmitted.


Client (Browser)                           Server (example.com)
      |                                           |
      | ----------- Client Hello ---------------> |  (Cipher suites, TLS version, SNI)
      | <---------- Server Hello -------------- |  (Chosen cipher, Certificate, Key Share)
      | <---------- Finished (Encrypted) ------- |  (Server validation & key exchange complete)
      | ----------- Finished (Encrypted) -----> |  (Client key exchange complete)
      |                                           |       | ======== Secure TLS Tunnel Active ======= |


1. **Client Hello:** The browser sends a `Client Hello` message containing:
   * Supported TLS versions (e.g., TLS 1.3).
   * A list of supported cryptographic cipher suites.
   * Server Name Indication (SNI) specifying `example.com` (critical for name-based virtual hosting).
   * Key share parameters for cryptographic key exchange.
2. **Server Hello & Parameters:** The server responds with:
   * The chosen TLS version and cipher suite.
   * Its **Digital Certificate** (issued by a trusted Certificate Authority) containing its public key.
   * Its cryptographic key share.
3. **Certificate Verification:** The browser validates the server's digital certificate:
   * Checks expiration dates.
   * Verifies the cryptographic signature against trusted root CA certificates stored in the browser/OS trust store.
   * Confirms the domain name matches the Subject Alternative Name (SAN) on the certificate.
4. **Key Exchange & Handshake Completion:** Both sides use their key shares (via Diffie-Hellman key exchange) to independently derive identical **session keys**. They exchange encrypted `Finished` messages to verify that the handshake was successful and uncompromised.
5. **Encrypted Tunnel:** All subsequent communication (HTTP requests and responses) is encrypted using symmetric encryption (e.g., AES-GCM or ChaCha20-Poly1305) secured by these session keys.



## 4. HTTP Request Generation and Transmission

Once the TLS tunnel is active, the browser constructs an HTTP/1.1, HTTP/2, or HTTP/3 request and transmits it over the secure connection.

### Request Structure
```http
GET / HTTP/2
Host: example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36...
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
Upgrade-Insecure-Requests: 1
```

* **Request Line:** Method (`GET`), URI (`/`), and HTTP protocol version.
* **Headers:** Metadata providing context about the client, supported compression formats (`Accept-Encoding`), preferred languages, and cookies.
* **Body:** Empty for a standard `GET` request (used primarily for resource retrieval).


## 5. Server-Side Processing

The request arrives at the server infrastructure hosting `example.com` (which may involve load balancers, reverse proxies like Nginx or HAProxy, and application servers).

1. **Reverse Proxy / Load Balancer Termination:** The SSL/TLS termination proxy decrypts the incoming packet and inspects the HTTP headers.
2. **Routing and Dispatch:** The web server maps the host (`example.com`) and path (`/`) to a specific virtual host, static file directory, or backend application worker (e.g., Node.js, Python/Django, PHP).
3. **Application Execution:** 
   * For static sites, the server retrieves `index.html` from the file system.
   * For dynamic applications, business logic executes, database queries run, and HTML is dynamically generated.
4. **Response Assembly:** The server prepares the status code, response headers, and payload body.



## 6. HTTP Response

The server sends the HTTP response back through the established TCP/TLS connection to the browser.

### Response Structure
```http
HTTP/2 200 OK
Content-Type: text/html; charset=UTF-8
Content-Encoding: br
Content-Length: 1256
Cache-Control: max-age=600
ETag: "3147526987"
Strict-Transport-Security: max-age=31536000; includeSubDomains
Date: Fri, 07 Aug 2026 19:41:30 GMT
```

* **Status Line:** HTTP version, Status Code (`200 OK`), and status message.
* **Response Headers:** Metadata describing content type (`text/html`), encoding (`br` for Brotli), caching directives (`Cache-Control`), and security policies.
* **Response Body:** The raw HTML markup of the webpage.

---

## 7. Browser Rendering and DOM Construction

Upon receiving the HTML response, the browser's rendering engine (e.g., Blink, Gecko, or WebKit) takes over to display the page visually. This is an incremental process:

### Step 1: Parsing HTML and Building the DOM
1. **Byte Stream Conversion:** Raw bytes are read from the network stream and converted into characters based on the specified character encoding (e.g., UTF-8).
2. **Tokenization:** The W3C HTML5 standard tokenizer breaks characters into distinct tokens (e.g., `<html>`, `<body>`, `<p>`, text content).
3. **Node Creation:** Tokens are converted into distinct document objects (nodes) containing properties and rules.
4. **DOM Tree Construction:** Nodes are linked together in a hierarchical parent-child tree structure known as the **Document Object Model (DOM)**.

### Step 2: Fetching Sub-Resources and Building CSSOM
1. As the HTML parser encounters references to external assets—such as CSS stylesheets (`<link rel="stylesheet">`), JavaScript scripts (`<script>`), and images (`<img>`)—it dispatches network requests to fetch them.
2. **CSSOM Construction:** CSS stylesheets are parsed similarly to HTML, generating the **CSS Object Model (CSSOM)**, which represents all style rules and inheritance properties.

### Step 3: JavaScript Execution
* If the parser encounters a blocking `<script>` tag, HTML parsing pauses while the script is downloaded, parsed, and executed by the JavaScript engine (e.g., V8). 
* Modern pages often use `async` or `defer` attributes on scripts to prevent blocking the primary DOM construction thread.

### Step 4: Render Tree Construction
1. The browser combines the **DOM Tree** and the **CSSOM Tree** into the **Render Tree**.
2. The Render Tree captures only visible elements (excluding invisible elements like `<head>` or elements styled with `display: none`).

### Step 5: Layout (Reflow)
* The browser calculates the exact geometric coordinates (position and size) of each node in the Render Tree relative to the viewport. This phase is known as **Layout** or **Reflow**.

### Step 6: Paint and Composite
1. **Painting:** The browser converts layout boxes into actual pixels on the screen, filling in text colors, borders, shadows, and background gradients.
2. **Compositing:** Layers are drawn separately and combined by the GPU (compositor thread) to render animations, scrolling, and stacking contexts smoothly.

Once painting is complete, the webpage is fully visible and interactive to the user.
