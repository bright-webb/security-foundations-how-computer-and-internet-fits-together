# Mission: Trace a Web Visit
## How Computers and the Internet Fit Together

### 1. Address Parts

The address used in this mission is:

`https://shop.example.com:8443/orders/list?id=42&sort=new#top`

A URL (Uniform Resource Locator) is an address that tells a browser where to find a resource and how to access it.

It consists of six main parts:

| Part | Value | Meaning |
|---|---|---|
| Scheme | `https` | Defines the protocol used to communicate with the server. HTTPS means the connection is encrypted using TLS. |
| Host | `shop.example.com` | Identifies the server or domain name the browser wants to reach. |
| Port | `8443` | Identifies the network service on the server that should receive the connection. |
| Path | `/orders/list` | Identifies the specific resource or endpoint being requested from the server. |
| Query | `id=42&sort=new` | Contains additional parameters sent to the server to influence the response. |
| Fragment | `top` | Identifies a specific section of the returned page. It is normally handled by the browser and is not sent to the server in the HTTP request. |

**What happens when a URL has no port?**

When a URL does not explicitly specify a port, the browser uses the default port associated with its scheme.

For example:

`https://example.com/products`

Because the URL uses HTTPS and does not specify a port, the browser uses port **443** by default.

For HTTP, the default port is **80**.

---

### 2. Query Parameters

The query section of our example URL is:

`?id=42&sort=new`

It contains two query parameters:

- `id = 42`: Identifies the specific order or resource being requested.
- `sort = new`: Tells the server that the results should be sorted by the newest entries.

The question mark (`?`) marks the beginning of the query string, while the ampersand (`&`) separates multiple parameters.

The browser sends these parameters to the server as part of the HTTP request.

---

### 3. Security

The example address is:

`https://shop.example.com:8443/orders/list?id=42&sort=new#top`

This address is **secure in terms of transport security** because it uses HTTPS.

HTTPS uses TLS (Transport Layer Security) to encrypt communication between the browser and the server. This helps protect information from being read or modified by unauthorized parties while it travels across the network.

The port `8443` does not make the connection insecure. It is simply a port commonly used for alternative HTTPS services.

However, HTTPS does not automatically mean that the website itself is trustworthy or free from vulnerabilities.

**Example of an insecure address:**

`http://shop.example.com/orders/list?id=42`

This address is insecure because it uses HTTP instead of HTTPS. Information exchanged between the browser and server is not protected by TLS encryption. Someone monitoring the network could potentially read or modify the traffic.

---

### 4. Host Kind

A host identifies the destination computer or server that a browser wants to communicate with.

There are different kinds of hosts:

**1. Name (Domain Name)**

Example: `shop.example.com`

A hostname is a human-readable name. DNS (Domain Name System) translates it into an IP address that computers can use to locate the server.

**2. Loopback Address**

Example: `127.0.0.1`

A loopback address points back to the computer currently being used. It is commonly called localhost and is useful when testing applications locally.

**3. Private Address**

Example: `192.168.1.10`

A private IP address is used inside a private network, such as a home or office network. It is not directly routable over the public internet.

Common private IPv4 ranges include:

- `10.0.0.0` to `10.255.255.255`
- `172.16.0.0` to `172.31.255.255`
- `192.168.0.0` to `192.168.255.255`

**4. Public Address**

Example: `8.8.8.8`

A public IP address is globally routable over the internet. It can identify a destination that is reachable through public internet routing, subject to network and firewall configuration.

**How to distinguish them:**

- A hostname contains readable words and domain extensions.
- A loopback address points to the local computer.
- A private address belongs to one of the reserved private IP ranges.
- A public address is outside the reserved private and special-purpose ranges and is globally routable.

---

### 5. Warning Signs

A URL can sometimes reveal suspicious activity before someone even opens the website. Understanding its structure helps identify potential security threats.

Here are some warning signs:

**1. Misspelled or Lookalike Domain Names**

Attackers sometimes register domains that look almost identical to legitimate websites to trick people into visiting them.

Example:

`https://paypa1.com/login`

The domain uses the number `1` instead of the letter `l`, potentially impersonating PayPal.

**2. Using HTTP for Sensitive Activities**

A website requesting passwords or payment information over an unencrypted HTTP connection is a security warning.

Example:

`http://bank.example.com/login`

The connection does not use HTTPS, so the information is not protected by TLS in transit.

**3. Unexpected or Suspicious Subdomains**

Attackers may use misleading subdomains to make a malicious address appear legitimate.

Example:

`https://paypal.com.attacker.example/login`

The actual registered domain is `attacker.example`, not `paypal.com`.

**4. Unusual URL Encoding or Hidden Characters**

Encoded characters can sometimes hide suspicious URL content or make an address difficult to understand.

Example:

`https://example.com/%2e%2e/admin`

The `%2e` sequence represents a period. Encoded path characters should be examined carefully because they can sometimes be involved in path manipulation attacks.

**5. Unexpected Ports**

An unfamiliar port does not automatically mean a website is malicious, but an unexpected service port can be a reason to investigate further.

Example:

`https://example.com:4444/admin`

The unusual port and administrative path deserve additional scrutiny.

A suspicious-looking URL is not automatically malicious. These warning signs are reasons to investigate the destination before trusting it.

---

### 6. The Trip: What Happens When Someone Visits a Web Address?

When someone enters:

`https://shop.example.com:8443/orders/list?id=42&sort=new#top`

into a browser, several things happen before the requested page appears.

The process can be explained in these steps:

1. **Reading the address:** The browser interprets the URL and identifies the scheme, hostname, port, path, query parameters and fragment.

2. **Looking up the name:** The browser needs to find the IP address associated with `shop.example.com`. It checks available DNS information and, if necessary, queries a DNS resolver.

3. **Connecting:** Once the IP address is resolved, the browser establishes a connection to the server using TCP on port `8443`. It then performs a TLS handshake to establish an encrypted HTTPS connection.

4. **Sending the request:** The browser sends an HTTP request to the server. The request contains the path `/orders/list` and the query parameters `id=42` and `sort=new`. The fragment `#top` is not included in the HTTP request.

5. **Receiving the page:** The server processes the request and sends back an HTTP response containing a status code, headers and usually HTML content. The browser processes the response, requests additional resources when necessary, and renders the page.

#### Mermaid Diagram

```mermaid
flowchart TD
    A["User enters URL in browser"] --> B["Browser reads and separates URL parts"]
    B --> C["DNS looks up shop.example.com"]
    C --> D["DNS returns server IP address"]
    D --> E["Browser connects to server on port 8443"]
    E --> F["TLS handshake establishes encryption"]
    F --> G["Browser sends HTTPS GET request"]
    G --> H["Server processes /orders/list?id=42&sort=new"]
    H --> I["Server returns HTTP response"]
    I --> J["Browser processes HTML and other resources"]
    J --> K["Browser renders the page at #top"]
```

The important point is that the browser does not communicate with a website using its domain name alone. It first needs to resolve that name into an IP address, establish a network connection, and then exchange HTTP messages with the server.

---

### 7. What a Computer Is Made Of

A computer has several important components, but three of the most fundamental are the CPU, memory (RAM) and storage.

I find the restaurant analogy useful for understanding how they work together.

Imagine a restaurant:

**1. CPU (Central Processing Unit) – The Chef**

The CPU is responsible for executing instructions and performing calculations.

Just as a chef prepares meals by following instructions and processing ingredients, the CPU executes program instructions and processes data.

When a browser loads a website, the CPU performs the operations required to process the page, execute JavaScript and handle other tasks.

**2. Memory (RAM) – The Kitchen Counter**

RAM is the computer's temporary working area. It holds the data and instructions that programs are actively using.

In a restaurant, the kitchen counter is where ingredients and tools are placed while the chef prepares a meal.

Similarly, when a browser is running, its active processes, open tabs and working data occupy RAM.

RAM is volatile, meaning its contents are generally lost when the computer is powered off.

**3. Storage – The Pantry or Refrigerator**

Storage keeps information for long periods, even when the computer is switched off.

In a restaurant, the pantry or refrigerator stores ingredients until they are needed.

Similarly, an SSD or HDD stores the operating system, applications, documents, images and other files.

Unlike RAM, storage is non-volatile, meaning its contents remain available after the computer is powered off.

**How they work together**

When I open a browser:

- The browser application is loaded from storage into RAM.
- The CPU executes the browser's instructions.
- RAM holds the information the browser is currently working with.
- The CPU processes the data and produces results that the browser displays.

All three components work together to make a computer function. The CPU processes, RAM provides temporary working space, and storage keeps information for long-term use.

---

## Conclusion

Understanding how computers and the internet fit together helps explain what happens behind the scenes when someone visits a website.

A URL is more than just a web address. It contains information that helps the browser identify a destination, establish a connection and request a resource.

Understanding DNS, IP addresses, ports, HTTPS, HTTP requests and computer hardware also provides a foundation for learning networking and cybersecurity.

These concepts are important because identifying how systems communicate makes it easier to understand where security vulnerabilities can occur.