# Mission: Trace a Web Visit
## How Computers and the Internet Fit Together

### 1. Address Parts

The URL used in this mission is:

`https://shop.example.com:8443/orders/list?id=42&sort=new#top`

A URL (Uniform Resource Locator) is an address that tells a browser where to find a resource and how to access it.

It has six main parts:

| Part | Value | Meaning |
|---|---|---|
| Scheme | `https` | Defines the protocol used to access the resource. HTTPS provides encrypted communication using TLS. |
| Host | `shop.example.com` | Identifies the server or domain name the browser wants to reach. |
| Port | `8443` | Identifies the network service on the destination server. |
| Path | `/orders/list` | Identifies the specific resource being requested. |
| Query | `id=42&sort=new` | Contains additional parameters sent to the server. |
| Fragment | `top` | Identifies a specific section of the page. It is handled by the browser and is not sent as part of the HTTP request. |

**What happens when a URL has no port?**

When a URL does not explicitly include a port, the browser automatically uses the default port associated with its scheme.

For example:

- `http://news.example.org` uses port **80** because it uses HTTP.
- `https://news.example.org` uses port **443** because it uses HTTPS.

The browser does not need the port to be written explicitly because it knows the default port for each scheme.

---

### 2. Query Parameters

The query section of the example URL is:

`?id=42&sort=new`

It contains two parameters:

- `id = 42`: Identifies the particular order or resource being requested.
- `sort = new`: Tells the server that the results should be sorted by the newest entries.

The question mark (`?`) starts the query string, while the ampersand (`&`) separates multiple parameters.

These parameters are included in the HTTP request sent to the server.

---

### 3. Security

The given address is:

`https://shop.example.com:8443/orders/list?id=42&sort=new#top`

**This address is secure in terms of its connection** because it uses HTTPS.

HTTPS uses TLS (Transport Layer Security) to encrypt communication between the browser and the server. This helps prevent unauthorized people from reading or modifying information while it travels across the network.

The port `8443` does not make the connection insecure. It is simply an alternative port commonly used for HTTPS services.

However, HTTPS does not guarantee that the website itself is legitimate or free from security vulnerabilities.

**Example of an insecure address:**

`http://shop.example.com/orders/list?id=42`

This address is insecure because it uses HTTP instead of HTTPS. HTTP does not encrypt communication using TLS. This means someone monitoring the network could potentially read or modify information exchanged between the browser and the server.

---

### 4. Host Kind

A host identifies the destination that a browser wants to communicate with. Hosts can be represented by domain names or IP addresses.

Here are four examples:

**1. Name (Domain Name)**

Example: `shop.example.com`

A domain name is a human-readable address. The Domain Name System (DNS) translates it into an IP address so that computers can locate the server.

**2. Loopback IP Address**

Example: `127.0.0.1`

Loopback addresses point back to the computer currently being used. The entire IPv4 range `127.0.0.0/8` is reserved for loopback purposes.

It is commonly used for local development and testing.

**3. Private IP Address**

Example: `192.168.1.10`

Private IP addresses are used within private networks, such as home, school and office networks. They are not directly routable over the public internet.

The three private IPv4 ranges are:

- `10.0.0.0/8`
- `172.16.0.0/12` (172.16.0.0 – 172.31.255.255)
- `192.168.0.0/16`

**4. Public IP Address**

Example: `8.8.8.8`

A public IP address is globally routable over the internet. It can be used to identify a destination on the public network, subject to its network configuration.

**How to tell them apart:**

- A name uses readable characters and domain extensions.
- A loopback IP belongs to the `127.0.0.0/8` range and points to the local machine.
- A private IP belongs to one of the three reserved private IPv4 ranges.
- A public IP is an address that is globally routable and is not part of a reserved private or special-purpose range.

---

### 5. Warning Signs

A URL can contain warning signs that suggest a website might be suspicious or attempting to deceive visitors.

Here are some examples:

**1. HTTP Instead of HTTPS**

A website that uses HTTP, especially when requesting sensitive information such as passwords or payment details, is a warning sign because the connection is not encrypted using TLS.

Example:

`http://bank.example.com/login`

The address uses HTTP rather than HTTPS, meaning information exchanged with the server is not protected by TLS.

**2. The User@Host Pattern**

A URL can contain a username or other information before the `@` symbol. This can be used to trick someone into thinking they are visiting a trusted website.

Example:

`https://google.com@attacker.example/login`

At first glance, someone might think the address belongs to Google. However, the actual hostname is `attacker.example`, not `google.com`.

The part before `@` is user information, while the hostname comes after it.

**3. Long or Deceptive Chains of Subdomains**

Attackers sometimes use long chains of subdomains to make a malicious address look like it belongs to a legitimate organisation.

Example:

`https://login.google.com.account.verify.attacker.example/signin`

Although the address contains the words `google.com`, the actual registered domain is `attacker.example`.

The real hostname must be identified by reading the domain from right to left, rather than trusting familiar words appearing at the beginning.

**4. Unusual or Unexpected Ports**

An unfamiliar port can be another reason to investigate a URL, particularly when it exposes an unexpected service.

Example:

`https://example.com:4444/admin`

Port `4444` is not the default HTTPS port. Its presence does not automatically mean the website is malicious, but it is worth investigating.

These warning signs do not prove that a website is malicious. They are indicators that should make someone examine the address more carefully before trusting it.

---

### 6. The Trip: What Happens When Someone Visits a Web Address?

When someone enters the following address into a browser:

`https://shop.example.com:8443/orders/list?id=42&sort=new#top`

several steps happen before the page appears.

**Step 1: Reading the address**

The browser reads and separates the URL into its components. It identifies HTTPS as the scheme, `shop.example.com` as the hostname, `8443` as the port, `/orders/list` as the path, and `id=42&sort=new` as the query.

**Step 2: Looking up the name**

The browser needs the IP address associated with `shop.example.com`. It checks available DNS information and, if necessary, contacts a DNS resolver to obtain the IP address.

**Step 3: Connecting to the server**

After obtaining the IP address, the browser establishes a TCP connection to the server on port `8443`.

Since the address uses HTTPS, the browser and server then perform a TLS handshake to establish an encrypted connection.

**Step 4: Sending the request**

The browser sends an HTTP request through the encrypted connection.

The request includes the path `/orders/list` and the query parameters `id=42` and `sort=new`.

The fragment `#top` is not included in the HTTP request because it is handled by the browser.

**Step 5: Receiving and displaying the page**

The server processes the request and sends an HTTP response containing a status code, headers and usually HTML content.

The browser processes the response, downloads additional resources such as CSS, JavaScript and images when necessary, and renders the page.

If the page contains an element with the `top` identifier, the browser can navigate to that section using the fragment.

#### Mermaid Diagram

```mermaid
flowchart TD
    A["User types the URL into the browser"] --> B["Browser reads and separates the URL parts"]
    B --> C["DNS looks up shop.example.com"]
    C --> D["DNS returns the server IP address"]
    D --> E["Browser connects to the server on port 8443"]
    E --> F["TLS handshake establishes an encrypted connection"]
    F --> G["Browser sends an HTTPS GET request"]
    G --> H["Server processes /orders/list?id=42&sort=new"]
    H --> I["Server sends an HTTP response"]
    I --> J["Browser processes HTML, CSS and JavaScript"]
    J --> K["Browser renders the page and handles #top"]
```

The important thing to understand is that a browser does not simply download a webpage by reading its URL. It must first resolve the hostname, establish a network connection, negotiate encryption and send an HTTP request before receiving the response.

---

### 7. What a Computer Is Made Of

Three important components of a computer are the CPU, memory (RAM) and storage. They perform different functions but work together to make the computer operate.

The restaurant analogy makes their responsibilities easier to understand.

**1. CPU (Central Processing Unit) – The Chef**

The CPU executes instructions and performs calculations.

In a restaurant, the chef takes ingredients and follows instructions to prepare meals.

Similarly, the CPU processes instructions from programs, performs calculations and controls many of the computer's operations.

When I open a browser, the CPU executes the instructions needed to run it and display webpages.

**2. Memory (RAM) – The Kitchen Counter**

RAM provides temporary working space for the computer. It holds data and instructions that programs are actively using.

In a restaurant, the kitchen counter is where the chef keeps ingredients and tools while preparing a meal.

Similarly, when I open a browser, its active processes, open tabs and working data occupy RAM.

RAM is volatile, meaning its contents are generally lost when the computer is switched off.

**3. Storage – The Pantry or Refrigerator**

Storage keeps information for long periods, even when the computer is switched off.

In a restaurant, the pantry or refrigerator stores ingredients until they are needed.

Similarly, an SSD or HDD stores the operating system, applications, documents, images and other files.

Unlike RAM, storage is non-volatile, meaning information remains available after the computer is powered off.

**How they work together**

When I open a browser:

- The browser application is loaded from storage into RAM.
- The CPU executes the browser's instructions.
- RAM holds the information the browser is currently working with.
- The CPU processes the data and produces results that the browser displays.

In simple terms, the CPU processes information, RAM provides temporary working space, and storage keeps information for long-term use.

---

## Conclusion

Understanding how computers and the internet fit together helps explain what happens behind the scenes when someone visits a website.

A URL contains information that helps a browser identify a destination, establish a connection and request a resource.

Understanding DNS, IP addresses, ports, HTTPS, HTTP requests and computer hardware also provides a foundation for understanding networking and cybersecurity.

These concepts are important because knowing how systems communicate makes it easier to understand where security vulnerabilities can occur.
