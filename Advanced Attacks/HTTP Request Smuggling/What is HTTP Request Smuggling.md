# What is HTTP Request Smuggling?

HTTP Request Smuggling is one of the most complex, stealthy, and dangerous vulnerabilities on the web. It exploits a fundamental misunderstanding between the different servers that make up a modern website.

**The Setup:**
Modern websites don't just have one server. They usually have a **Front-End Server** (like a Load Balancer or Reverse Proxy) facing the public internet, and a **Back-End Server** (the actual application) hidden behind it.
They communicate over a single, massive, persistent TCP connection, firing thousands of HTTP requests back and forth every second like a conveyor belt.

**The Flaw:**
When you send an HTTP request, how does the Front-End know where your request ends and the next user's request begins? It looks at specific headers indicating the length of your message.
Request Smuggling happens when a hacker crafts a highly ambiguous, mutated HTTP request. 

**The Exploit:**
1. The hacker sends this weird request.
2. The Front-End server looks at it, misinterprets the length, and thinks it's a perfectly normal, single request. It forwards it down the conveyor belt.
3. The Back-End server receives it, but parses the length *differently*. It thinks the hacker sent *two* requests. 
4. The Back-End processes the first part as normal. 
5. But the second part of the hacker's request is "smuggled" in. It sits on the conveyor belt, waiting.
6. When the very next innocent user sends their request, it crashes into the hacker's smuggled data, combining them into one horrific, malicious request.

**Where to Look (Golden Points):**
*   **Load Balancers & Proxies:** This attack only works on complex architectures (AWS, Cloudflare, HAProxy sitting in front of Apache/Node). You cannot smuggle requests if there is only one server.

<br>

# Prevention / Mitigation
*   **Use HTTP/2 End-to-End:** HTTP/2 uses a binary framing mechanism that relies on explicit lengths, making the ambiguities of `Transfer-Encoding` vs `Content-Length` impossible.
*   **Reject Ambiguous Requests:** Configure the front-end server to aggressively drop any request that contains both a `Content-Length` and a `Transfer-Encoding` header, as this is a massive red flag.
*   **Normalize Frontend/Backend:** Ensure the load balancer and the backend application use the exact same server software, or strictly enforce standard HTTP/1.1 RFC compliance across the entire infrastructure chain.
