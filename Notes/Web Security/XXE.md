
XEE (XML external entity injection) is a web security vulnerability that allows an attacker to interfere with an application's processing of XML data. It often allows an attacker to view files on the application server filesystem, and to interact with any back-end or external systems that the application itself can access.

### XXE types:
- **Exploiting XXE to retrieve files** - attack that retrieves an arbitrary file from the server's filesystem
	`<!DOCTYPE stock [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>`
	`<stockCheck><productId>&xxe;</productId></stockCheck>`
	
- **Exploiting XXE to perform SSRF attacks** - attack that can be used to perform server-side request forge
	`<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "http://internal.vulnerable-website.com/"> ]>`

- **Blind XXE vulnerabilities** - application is vulnerable to XXE injection but does not return the values of any defined external entities within its responses