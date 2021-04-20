# ZAP Scanning Report


## Summary of Alerts

| Risk Level | Number of Alerts |
| --- | --- |
| High | 2 |
| Medium | 5 |
| Low | 14 |
| Informational | 12 |




## Alerts

| Name | Risk Level | Number of Instances |
| --- | --- | --- |
| Anti-CSRF Tokens Check | High | 4 |
| Cross Site Scripting (DOM Based) | High | 1 |
| Content Security Policy (CSP) Header Not Set | Medium | 11 |
| Cross-Domain Misconfiguration | Medium | 2 |
| Example Passive Scan Rule: Denial of Service | Medium | 15 |
| HTTP Only Site | Medium | 1 |
| X-Frame-Options Header Not Set | Medium | 11 |
| Absence of Anti-CSRF Tokens | Low | 12 |
| Active Vulnerability title | Low | 2 |
| Content Security Policy (CSP) Header Not Set | Low | 3 |
| Cookie No HttpOnly Flag | Low | 1 |
| Cookie Slack Detector | Low | 12 |
| Cookie Without SameSite Attribute | Low | 2 |
| Feature Policy Header Not Set | Low | 11 |
| In Page Banner Information Leak | Low | 3 |
| Incomplete or No Cache-control and Pragma HTTP Header Set | Low | 9 |
| Insufficient Site Isolation Against Spectre Vulnerability | Low | 9 |
| Server Leaks Version Information via "Server" HTTP Response Header Field | Low | 12 |
| Strict-Transport-Security Header Not Set | Low | 11 |
| X-Backend-Server Header Information Leak | Low | 1 |
| X-Content-Type-Options Header Missing | Low | 21 |
| Base64 Disclosure | Informational | 12 |
| Charset Mismatch  | Informational | 1 |
| Cookie Slack Detector | Informational | 3 |
| Information Disclosure - Suspicious Comments | Informational | 18 |
| Loosely Scoped Cookie | Informational | 4 |
| Modern Web Application | Informational | 12 |
| Non-Storable Content | Informational | 3 |
| Retrieved from Cache | Informational | 11 |
| Storable and Cacheable Content | Informational | 21 |
| Timestamp Disclosure - Unix | Informational | 7 |
| User Agent Fuzzer | Informational | 42 |
| User Controllable HTML Element Attribute (Potential XSS) | Informational | 10 |
| This is a test | 				False Positives: | 1 |




## Alert Detail



### [ Anti-CSRF Tokens Check ](https://www.zaproxy.org/docs/alerts/20012/)



##### High (Medium)

### Description

A cross-site request forgery is an attack that involves forcing a victim to send an HTTP request to a target destination without their knowledge or intent in order to perform an action as the victim. The underlying cause is application functionality using predictable URL/form actions in a repeatable way. The nature of the attack is that CSRF exploits the trust that a web site has for a user. By contrast, cross-site scripting (XSS) exploits the trust that a user has for a web site. Like XSS, CSRF attacks are not necessarily cross-site, but they can be. Cross-site request forgery is also known as CSRF, XSRF, one-click attack, session riding, confused deputy, and sea surf.

CSRF attacks are effective in a number of situations, including:
    * The victim has an active session on the target site.
    * The victim is authenticated via HTTP auth on the target site.
    * The victim is on the same local network as the target site.

CSRF has primarily been used to perform an action against a target site using the victim's privileges, but recent techniques have been discovered to disclose information by gaining access to the response. The risk of information disclosure is dramatically increased when the target site is vulnerable to XSS, because XSS can be used as a platform for CSRF, allowing the attack to operate within the bounds of the same-origin policy.

* URL: [ http://localhost:8080/bodgeit/basket.jsp ](http://localhost:8080/bodgeit/basket.jsp)
  * Method: `GET`
  * Evidence: `<form action="basket.jsp" method="post">`
* URL: [ http://localhost:8080/bodgeit/login.jsp ](http://localhost:8080/bodgeit/login.jsp)
  * Method: `GET`
  * Evidence: `<form method="POST">`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=16 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=16)
  * Method: `GET`
  * Evidence: `<form action="basket.jsp" method="post">`
* URL: [ http://localhost:8080/bodgeit/search.jsp ](http://localhost:8080/bodgeit/search.jsp)
  * Method: `GET`
  * Evidence: `<FORM name='query' method='GET'>`

Instances: 4

### Solution

Phase: Architecture and Design
Use a vetted library or framework that does not allow this weakness to occur or provides constructs that make this weakness easier to avoid.
For example, use anti-CSRF packages such as the OWASP CSRFGuard.

Phase: Implementation
Ensure that your application is free of cross-site scripting issues, because most CSRF defenses can be bypassed using attacker-controlled script.

Phase: Architecture and Design
Generate a unique nonce for each form, place the nonce into the form, and verify the nonce upon receipt of the form. Be sure that the nonce is not predictable (CWE-330).
Note that this can be bypassed using XSS.

Identify especially dangerous operations. When the user performs a dangerous operation, send a separate confirmation request to ensure that the user intended to perform that operation.
Note that this can be bypassed using XSS.

Use the ESAPI Session Management control.
This control includes a component for CSRF.

Do not use the GET method for any request that triggers a state change.

Phase: Implementation
Check the HTTP Referer header to see if the request originated from an expected page. This could break legitimate functionality, because users or proxies may have disabled sending the Referer for privacy reasons.

### Reference


* [ http://projects.webappsec.org/Cross-Site-Request-Forgery ](http://projects.webappsec.org/Cross-Site-Request-Forgery)
* [ http://cwe.mitre.org/data/definitions/352.html ](http://cwe.mitre.org/data/definitions/352.html)


#### CWE Id: [ 352 ](https://cwe.mitre.org/data/definitions/352.html)


#### WASC Id: 9


### [ Cross Site Scripting (DOM Based) ](https://www.zaproxy.org/docs/alerts/40026/)



##### High (Medium)

### Description

Cross-site Scripting (XSS) is an attack technique that involves echoing attacker-supplied code into a user's browser instance. A browser instance can be a standard web browser client, or a browser object embedded in a software product such as the browser within WinAmp, an RSS reader, or an email client. The code itself is usually written in HTML/JavaScript, but may also extend to VBScript, ActiveX, Java, Flash, or any other browser-supported technology.
When an attacker gets a user's browser to execute his/her code, the code will run within the security context (or zone) of the hosting web site. With this level of privilege, the code has the ability to read, modify and transmit any sensitive data accessible by the browser. A Cross-site Scripted user could have his/her account hijacked (cookie theft), their browser redirected to another location, or possibly shown fraudulent content delivered by the web site they are visiting. Cross-site Scripting attacks essentially compromise the trust relationship between a user and the web site. Applications utilizing browser object instances which load content from the file system may execute code under the local machine zone allowing for system compromise.

There are three types of Cross-site Scripting attacks: non-persistent, persistent and DOM-based.
Non-persistent attacks and DOM-based attacks require a user to either visit a specially crafted link laced with malicious code, or visit a malicious web page containing a web form, which when posted to the vulnerable site, will mount the attack. Using a malicious form will oftentimes take place when the vulnerable resource only accepts HTTP POST requests. In such a case, the form can be submitted automatically, without the victim's knowledge (e.g. by using JavaScript). Upon clicking on the malicious link or submitting the malicious form, the XSS payload will get echoed back and will get interpreted by the user's browser and execute. Another technique to send almost arbitrary requests (GET and POST) is by using an embedded client, such as Adobe Flash.
Persistent attacks occur when the malicious code is submitted to a web site where it's stored for a period of time. Examples of an attacker's favorite targets often include message board posts, web mail messages, and web chat software. The unsuspecting user is not required to interact with any additional site/link (e.g. an attacker site or a malicious link sent via email), just simply view the web page containing the code.

* URL: [ http://localhost:8080/bodgeit/search.jsp%23jaVasCript:/*-/*%60/*%5C%60/*'/*%22/**/(/*%20*/oNcliCk=alert()%20)//%250D%250A%250d%250a//%3C/stYle/%3C/titLe/%3C/teXtarEa/%3C/scRipt/--!%3E%5Cx3csVg/%3CsVg/oNloAd=alert()//%3E%5Cx3e ](http://localhost:8080/bodgeit/search.jsp%23jaVasCript:/*-/*%60/*%5C%60/*'/*%22/**/(/*%20*/oNcliCk=alert(&29%20&29//%250D%250A%250d%250a//%3C/stYle/%3C/titLe/%3C/teXtarEa/%3C/scRipt/--!%3E%5Cx3csVg/%3CsVg/oNloAd=alert(&29//%3E%5Cx3e)
  * Method: `GET`
  * Evidence: ``

Instances: 1

### Solution

Phase: Architecture and Design
Use a vetted library or framework that does not allow this weakness to occur or provides constructs that make this weakness easier to avoid.
Examples of libraries and frameworks that make it easier to generate properly encoded output include Microsoft's Anti-XSS library, the OWASP ESAPI Encoding module, and Apache Wicket.

Phases: Implementation; Architecture and Design
Understand the context in which your data will be used and the encoding that will be expected. This is especially important when transmitting data between different components, or when generating outputs that can contain multiple encodings at the same time, such as web pages or multi-part mail messages. Study all expected communication protocols and data representations to determine the required encoding strategies.
For any data that will be output to another web page, especially any data that was received from external inputs, use the appropriate encoding on all non-alphanumeric characters.
Consult the XSS Prevention Cheat Sheet for more details on the types of encoding and escaping that are needed.

Phase: Architecture and Design
For any security checks that are performed on the client side, ensure that these checks are duplicated on the server side, in order to avoid CWE-602. Attackers can bypass the client-side checks by modifying values after the checks have been performed, or by changing the client to remove the client-side checks entirely. Then, these modified values would be submitted to the server.

If available, use structured mechanisms that automatically enforce the separation between data and code. These mechanisms may be able to provide the relevant quoting, encoding, and validation automatically, instead of relying on the developer to provide this capability at every point where output is generated.

Phase: Implementation
For every web page that is generated, use and specify a character encoding such as ISO-8859-1 or UTF-8. When an encoding is not specified, the web browser may choose a different encoding by guessing which encoding is actually being used by the web page. This can cause the web browser to treat certain sequences as special, opening up the client to subtle XSS attacks. See CWE-116 for more mitigations related to encoding/escaping.

To help mitigate XSS attacks against the user's session cookie, set the session cookie to be HttpOnly. In browsers that support the HttpOnly feature (such as more recent versions of Internet Explorer and Firefox), this attribute can prevent the user's session cookie from being accessible to malicious client-side scripts that use document.cookie. This is not a complete solution, since HttpOnly is not supported by all browsers. More importantly, XMLHTTPRequest and other powerful browser technologies provide read access to HTTP headers, including the Set-Cookie header in which the HttpOnly flag is set.

Assume all input is malicious. Use an "accept known good" input validation strategy, i.e., use an allow list of acceptable inputs that strictly conform to specifications. Reject any input that does not strictly conform to specifications, or transform it into something that does. Do not rely exclusively on looking for malicious or malformed inputs (i.e., do not rely on a deny list). However, deny lists can be useful for detecting potential attacks or determining which inputs are so malformed that they should be rejected outright.

When performing input validation, consider all potentially relevant properties, including length, type of input, the full range of acceptable values, missing or extra inputs, syntax, consistency across related fields, and conformance to business rules. As an example of business rule logic, "boat" may be syntactically valid because it only contains alphanumeric characters, but it is not valid if you are expecting colors such as "red" or "blue."

Ensure that you perform input validation at well-defined interfaces within the application. This will help protect the application even if a component is reused or moved elsewhere.

### Reference


* [ http://projects.webappsec.org/Cross-Site-Scripting ](http://projects.webappsec.org/Cross-Site-Scripting)
* [ http://cwe.mitre.org/data/definitions/79.html ](http://cwe.mitre.org/data/definitions/79.html)


#### CWE Id: [ 79 ](https://cwe.mitre.org/data/definitions/79.html)


#### WASC Id: 8


### [ Content Security Policy (CSP) Header Not Set ](https://www.zaproxy.org/docs/alerts/10038/)



##### Medium (High)

### Description

Content Security Policy (CSP) is an added layer of security that helps to detect and mitigate certain types of attacks, including Cross Site Scripting (XSS) and data injection attacks. These attacks are used for everything from data theft to site defacement or distribution of malware. CSP provides a set of standard HTTP headers that allow website owners to declare approved sources of content that browsers should be allowed to load on that page — covered types are JavaScript, CSS, HTML frames, fonts, images and embeddable objects such as Java applets, ActiveX, audio and video files.

* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/basket.jsp ](http://localhost:8080/bodgeit/basket.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/login.jsp ](http://localhost:8080/bodgeit/login.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Ftypeid=5 ](http://localhost:8080/bodgeit/product.jsp%3Ftypeid=5)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Ftypeid=6 ](http://localhost:8080/bodgeit/product.jsp%3Ftypeid=6)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/search.jsp ](http://localhost:8080/bodgeit/search.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/robots.txt ](http://localhost:8080/robots.txt)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/sitemap.xml ](http://localhost:8080/sitemap.xml)
  * Method: `GET`
  * Evidence: ``

Instances: 11

### Solution

Ensure that your web server, application server, load balancer, etc. is configured to set the Content-Security-Policy header, to achieve optimal browser support: "Content-Security-Policy" for Chrome 25+, Firefox 23+ and Safari 7+, "X-Content-Security-Policy" for Firefox 4.0+ and Internet Explorer 10+, and "X-WebKit-CSP" for Chrome 14+ and Safari 6+.

### Reference


* [ https://developer.mozilla.org/en-US/docs/Web/Security/CSP/Introducing_Content_Security_Policy ](https://developer.mozilla.org/en-US/docs/Web/Security/CSP/Introducing_Content_Security_Policy)
* [ https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html ](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
* [ http://www.w3.org/TR/CSP/ ](http://www.w3.org/TR/CSP/)
* [ http://w3c.github.io/webappsec/specs/content-security-policy/csp-specification.dev.html ](http://w3c.github.io/webappsec/specs/content-security-policy/csp-specification.dev.html)
* [ http://www.html5rocks.com/en/tutorials/security/content-security-policy/ ](http://www.html5rocks.com/en/tutorials/security/content-security-policy/)
* [ http://caniuse.com/#feat=contentsecuritypolicy ](http://caniuse.com/#feat=contentsecuritypolicy)
* [ http://content-security-policy.com/ ](http://content-security-policy.com/)


#### CWE Id: [ 16 ](https://cwe.mitre.org/data/definitions/16.html)


#### WASC Id: 15


### [ Cross-Domain Misconfiguration ](https://www.zaproxy.org/docs/alerts/10098/)



##### Medium (Medium)

### Description

Web browser data loading may be possible, due to a Cross Origin Resource Sharing (CORS) misconfiguration on the web server

* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records)
  * Method: `GET`
  * Evidence: `Access-Control-Allow-Origin: *`
* URL: [ https://location.services.mozilla.com/v1/country%3Fkey=7e40f68c-7938-4c5d-9f95-e61647c213eb ](https://location.services.mozilla.com/v1/country%3Fkey=7e40f68c-7938-4c5d-9f95-e61647c213eb)
  * Method: `GET`
  * Evidence: `Access-Control-Allow-Origin: *`

Instances: 2

### Solution

Ensure that sensitive data is not available in an unauthenticated manner (using IP address white-listing, for instance).
Configure the "Access-Control-Allow-Origin" HTTP header to a more restrictive set of domains, or remove all CORS headers entirely, to allow the web browser to enforce the Same Origin Policy (SOP) in a more restrictive manner.

### Reference


* [ http://www.hpenterprisesecurity.com/vulncat/en/vulncat/vb/html5_overly_permissive_cors_policy.html ](http://www.hpenterprisesecurity.com/vulncat/en/vulncat/vb/html5_overly_permissive_cors_policy.html)


#### CWE Id: [ 264 ](https://cwe.mitre.org/data/definitions/264.html)


#### WASC Id: 14


### [ Example Passive Scan Rule: Denial of Service ](https://www.zaproxy.org/docs/alerts/60000/)



##### Medium (Medium)

### Description

Denial of Service (DoS) is an attack technique with the intent of preventing a web site from serving normal user activity. DoS attacks, which are easily normally applied to the network layer, are also possible at the application layer. These malicious attacks can succeed by starving a system of critical resources, vulnerability exploit, or abuse of functionality.

Many times DoS attacks will attempt to consume all of a web site's available system resources such as: CPU, memory, disk space etc. When any one of these critical resources reach full utilization, the web site will normally be inaccessible.

As today's web application environments include a web server, database server and an authentication server, DoS at the application layer may target each of these independent components. Unlike DoS at the network layer, where a large number of connection attempts are required, DoS at the application layer is a much simpler task to perform.

* URL: [ http://localhost:8080/bodgeit ](http://localhost:8080/bodgeit)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/basket.jsp ](http://localhost:8080/bodgeit/basket.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js/ ](http://localhost:8080/bodgeit/js/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=3 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=3)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Ftypeid=2 ](http://localhost:8080/bodgeit/product.jsp%3Ftypeid=2)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/blocklists/collections/gfx%3F_expected=1606146402211 ](https://firefox.settings.services.mozilla.com/v1/buckets/blocklists/collections/gfx%3F_expected=1606146402211)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/hijack-blocklists%3F_expected=1605801189258 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/hijack-blocklists%3F_expected=1605801189258)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/password-recipes%3F_expected=1600889167888 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/password-recipes%3F_expected=1600889167888)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/url-classifier-skip-urls/changeset%3F_expected=1606870304609 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/url-classifier-skip-urls/changeset%3F_expected=1606870304609)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30 ](https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/except-flash-digest256/1604686195 ](https://tracking-protection.cdn.mozilla.net/except-flash-digest256/1604686195)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/mozstd-trackwhite-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/mozstd-trackwhite-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/social-tracking-protection-twitter-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/social-tracking-protection-twitter-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``

Instances: 15

### Solution

Phase: Architecture and Design

Design throttling mechanisms into the system architecture. The best protection is to limit the amount of resources that an unauthorized user can cause to be expended. A strong authentication and access control model will help prevent such attacks from occurring in the first place. The login application should be protected against DoS attacks as much as possible. Limiting the database access, perhaps by caching result sets, can help minimize the resources expended. To further limit the potential for a DoS attack, consider tracking the rate of requests received from users and blocking requests that exceed a defined rate threshold.

Mitigation of resource exhaustion attacks requires that the target system either:
      recognizes the attack and denies that user further access for a given amount of time, or
      uniformly throttles all requests in order to make it more difficult to consume resources more quickly than they can again be freed. 

The first of these solutions is an issue in itself though, since it may allow attackers to prevent the use of the system by a particular valid user. If the attacker impersonates the valid user, he may be able to prevent the user from accessing the server in question.

The second solution is simply difficult to effectively institute -- and even when properly done, it does not provide a full solution. It simply makes the attack require more resources on the part of the attacker.

Ensure that protocols have specific limits of scale placed on them.

Phase: Implementation
Ensure that all failures in resource allocation place the system into a safe posture.

### Reference


* [ http://projects.webappsec.org/Denial-of-Service ](http://projects.webappsec.org/Denial-of-Service)
* [ http://cwe.mitre.org/data/definitions/400.html ](http://cwe.mitre.org/data/definitions/400.html)




### [ HTTP Only Site ](https://www.zaproxy.org/docs/alerts/10106/)



##### Medium (Medium)

### Description

The site is only served under HTTP and not HTTPS.

* URL: [ http://localhost:8080/bodgeit ](http://localhost:8080/bodgeit)
  * Method: `GET`
  * Evidence: ``

Instances: 1

### Solution

Configure your web or application server to use SSL (https).

### Reference


* [ https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html ](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html)
* [ https://letsencrypt.org/ ](https://letsencrypt.org/)


#### CWE Id: [ 311 ](https://cwe.mitre.org/data/definitions/311.html)


#### WASC Id: 4


### [ X-Frame-Options Header Not Set ](https://www.zaproxy.org/docs/alerts/10020/)



##### Medium (Medium)

### Description

X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.

* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/basket.jsp ](http://localhost:8080/bodgeit/basket.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/login.jsp ](http://localhost:8080/bodgeit/login.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Ftypeid=3 ](http://localhost:8080/bodgeit/product.jsp%3Ftypeid=3)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Ftypeid=5 ](http://localhost:8080/bodgeit/product.jsp%3Ftypeid=5)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Ftypeid=6 ](http://localhost:8080/bodgeit/product.jsp%3Ftypeid=6)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Ftypeid=7 ](http://localhost:8080/bodgeit/product.jsp%3Ftypeid=7)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/search.jsp ](http://localhost:8080/bodgeit/search.jsp)
  * Method: `GET`
  * Evidence: ``

Instances: 11

### Solution

Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY. ALLOW-FROM allows specific websites to frame the web page in supported web browsers).

### Reference


* [ https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options)


#### CWE Id: [ 16 ](https://cwe.mitre.org/data/definitions/16.html)


#### WASC Id: 15


### [ Absence of Anti-CSRF Tokens ](https://www.zaproxy.org/docs/alerts/10202/)



##### Low (Medium)

### Description

No Anti-CSRF tokens were found in a HTML submission form.
A cross-site request forgery is an attack that involves forcing a victim to send an HTTP request to a target destination without their knowledge or intent in order to perform an action as the victim. The underlying cause is application functionality using predictable URL/form actions in a repeatable way. The nature of the attack is that CSRF exploits the trust that a web site has for a user. By contrast, cross-site scripting (XSS) exploits the trust that a user has for a web site. Like XSS, CSRF attacks are not necessarily cross-site, but they can be. Cross-site request forgery is also known as CSRF, XSRF, one-click attack, session riding, confused deputy, and sea surf.

CSRF attacks are effective in a number of situations, including:
    * The victim has an active session on the target site.
    * The victim is authenticated via HTTP auth on the target site.
    * The victim is on the same local network as the target site.

CSRF has primarily been used to perform an action against a target site using the victim's privileges, but recent techniques have been discovered to disclose information by gaining access to the response. The risk of information disclosure is dramatically increased when the target site is vulnerable to XSS, because XSS can be used as a platform for CSRF, allowing the attack to operate within the bounds of the same-origin policy.

* URL: [ http://localhost:8080/bodgeit/basket.jsp ](http://localhost:8080/bodgeit/basket.jsp)
  * Method: `GET`
  * Evidence: `<form action="basket.jsp" method="post">`
* URL: [ http://localhost:8080/bodgeit/login.jsp ](http://localhost:8080/bodgeit/login.jsp)
  * Method: `GET`
  * Evidence: `<form method="POST">`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=1 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=1)
  * Method: `GET`
  * Evidence: `<form action="basket.jsp" method="post">`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=10 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=10)
  * Method: `GET`
  * Evidence: `<form action="basket.jsp" method="post">`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=19 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=19)
  * Method: `GET`
  * Evidence: `<form action="basket.jsp" method="post">`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=2 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=2)
  * Method: `GET`
  * Evidence: `<form action="basket.jsp" method="post">`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=22 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=22)
  * Method: `GET`
  * Evidence: `<form action="basket.jsp" method="post">`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=3 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=3)
  * Method: `GET`
  * Evidence: `<form action="basket.jsp" method="post">`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=31 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=31)
  * Method: `GET`
  * Evidence: `<form action="basket.jsp" method="post">`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=4 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=4)
  * Method: `GET`
  * Evidence: `<form action="basket.jsp" method="post">`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=7 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=7)
  * Method: `GET`
  * Evidence: `<form action="basket.jsp" method="post">`
* URL: [ http://localhost:8080/bodgeit/search.jsp ](http://localhost:8080/bodgeit/search.jsp)
  * Method: `GET`
  * Evidence: `<FORM name='query' method='GET'>`

Instances: 12

### Solution

Phase: Architecture and Design
Use a vetted library or framework that does not allow this weakness to occur or provides constructs that make this weakness easier to avoid.
For example, use anti-CSRF packages such as the OWASP CSRFGuard.

Phase: Implementation
Ensure that your application is free of cross-site scripting issues, because most CSRF defenses can be bypassed using attacker-controlled script.

Phase: Architecture and Design
Generate a unique nonce for each form, place the nonce into the form, and verify the nonce upon receipt of the form. Be sure that the nonce is not predictable (CWE-330).
Note that this can be bypassed using XSS.

Identify especially dangerous operations. When the user performs a dangerous operation, send a separate confirmation request to ensure that the user intended to perform that operation.
Note that this can be bypassed using XSS.

Use the ESAPI Session Management control.
This control includes a component for CSRF.

Do not use the GET method for any request that triggers a state change.

Phase: Implementation
Check the HTTP Referer header to see if the request originated from an expected page. This could break legitimate functionality, because users or proxies may have disabled sending the Referer for privacy reasons.

### Reference


* [ http://projects.webappsec.org/Cross-Site-Request-Forgery ](http://projects.webappsec.org/Cross-Site-Request-Forgery)
* [ http://cwe.mitre.org/data/definitions/352.html ](http://cwe.mitre.org/data/definitions/352.html)


#### CWE Id: [ 352 ](https://cwe.mitre.org/data/definitions/352.html)


#### WASC Id: 9


### [ Active Vulnerability title ](https://www.zaproxy.org/docs/alerts/50000/)



##### Low (Low)

### Description

Full description

* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=Your+attack ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=Your+attack)
  * Method: `GET`
  * Evidence: `Evidence`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Ftypeid=Your+attack ](http://localhost:8080/bodgeit/product.jsp%3Ftypeid=Your+attack)
  * Method: `GET`
  * Evidence: `Evidence`

Instances: 2

### Solution

The solution

### Reference


* [ References ](References)




### [ Content Security Policy (CSP) Header Not Set ](https://www.zaproxy.org/docs/alerts/10038/)



##### Low (Medium)

### Description

Content Security Policy (CSP) is an added layer of security that helps to detect and mitigate certain types of attacks, including Cross Site Scripting (XSS) and data injection attacks. These attacks are used for everything from data theft to site defacement or distribution of malware. CSP provides a set of standard HTTP headers that allow website owners to declare approved sources of content that browsers should be allowed to load on that page — covered types are JavaScript, CSS, HTML frames, fonts, images and embeddable objects such as Java applets, ActiveX, audio and video files.

* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``

Instances: 3

### Solution

Ensure that your web server, application server, load balancer, etc. is configured to set the Content-Security-Policy header, to achieve optimal browser support: "Content-Security-Policy" for Chrome 25+, Firefox 23+ and Safari 7+, "X-Content-Security-Policy" for Firefox 4.0+ and Internet Explorer 10+, and "X-WebKit-CSP" for Chrome 14+ and Safari 6+.

### Reference


* [ https://developer.mozilla.org/en-US/docs/Web/Security/CSP/Introducing_Content_Security_Policy ](https://developer.mozilla.org/en-US/docs/Web/Security/CSP/Introducing_Content_Security_Policy)
* [ https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html ](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
* [ http://www.w3.org/TR/CSP/ ](http://www.w3.org/TR/CSP/)
* [ http://w3c.github.io/webappsec/specs/content-security-policy/csp-specification.dev.html ](http://w3c.github.io/webappsec/specs/content-security-policy/csp-specification.dev.html)
* [ http://www.html5rocks.com/en/tutorials/security/content-security-policy/ ](http://www.html5rocks.com/en/tutorials/security/content-security-policy/)
* [ http://caniuse.com/#feat=contentsecuritypolicy ](http://caniuse.com/#feat=contentsecuritypolicy)
* [ http://content-security-policy.com/ ](http://content-security-policy.com/)


#### CWE Id: [ 16 ](https://cwe.mitre.org/data/definitions/16.html)


#### WASC Id: 15


### [ Cookie No HttpOnly Flag ](https://www.zaproxy.org/docs/alerts/10010/)



##### Low (Medium)

### Description

A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.

* URL: [ http://localhost:8080/bodgeit/basket.jsp ](http://localhost:8080/bodgeit/basket.jsp)
  * Method: `GET`
  * Evidence: `Set-Cookie: b_id`

Instances: 1

### Solution

Ensure that the HttpOnly flag is set for all cookies.

### Reference


* [ https://owasp.org/www-community/HttpOnly ](https://owasp.org/www-community/HttpOnly)


#### CWE Id: [ 16 ](https://cwe.mitre.org/data/definitions/16.html)


#### WASC Id: 13


### [ Cookie Slack Detector ](https://www.zaproxy.org/docs/alerts/90027/)



##### Low (Low)

### Description

Repeated GET requests: drop a different cookie each time, followed by normal request with all cookies to stabilize session, compare responses against original baseline GET. This can reveal areas where cookie based authentication/attributes are not actually enforced.

* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/basket.jsp ](http://localhost:8080/bodgeit/basket.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js ](http://localhost:8080/bodgeit/js)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js/ ](http://localhost:8080/bodgeit/js/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js/util.js ](http://localhost:8080/bodgeit/js/util.js)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/login.jsp ](http://localhost:8080/bodgeit/login.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=16 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=16)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Ftypeid=4 ](http://localhost:8080/bodgeit/product.jsp%3Ftypeid=4)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/score.jsp ](http://localhost:8080/bodgeit/score.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/search.jsp ](http://localhost:8080/bodgeit/search.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/style.css ](http://localhost:8080/bodgeit/style.css)
  * Method: `GET`
  * Evidence: ``

Instances: 12

### Solution



### Reference


* [ http://projects.webappsec.org/Fingerprinting ](http://projects.webappsec.org/Fingerprinting)


#### CWE Id: [ 200 ](https://cwe.mitre.org/data/definitions/200.html)


#### WASC Id: 45


### [ Cookie Without SameSite Attribute ](https://www.zaproxy.org/docs/alerts/10054/)



##### Low (Medium)

### Description

A cookie has been set without the SameSite attribute, which means that the cookie can be sent as a result of a 'cross-site' request. The SameSite attribute is an effective counter measure to cross-site request forgery, cross-site script inclusion, and timing attacks.

* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: `Set-Cookie: JSESSIONID`
* URL: [ http://localhost:8080/bodgeit/basket.jsp ](http://localhost:8080/bodgeit/basket.jsp)
  * Method: `GET`
  * Evidence: `Set-Cookie: b_id`

Instances: 2

### Solution

Ensure that the SameSite attribute is set to either 'lax' or ideally 'strict' for all cookies.

### Reference


* [ https://tools.ietf.org/html/draft-ietf-httpbis-cookie-same-site ](https://tools.ietf.org/html/draft-ietf-httpbis-cookie-same-site)


#### CWE Id: [ 16 ](https://cwe.mitre.org/data/definitions/16.html)


#### WASC Id: 13


### [ Feature Policy Header Not Set ](https://www.zaproxy.org/docs/alerts/10063/)



##### Low (Medium)

### Description

Feature Policy Header is an added layer of security that helps to restrict from unauthorized access or usage of browser/client features by web resources. This policy ensures the user privacy by limiting or specifying the features of the browsers can be used by the web resources. Feature Policy provides a set of standard HTTP headers that allow website owners to limit which features of browsers can be used by the page such as camera, microphone, location, full screen etc.

* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/basket.jsp ](http://localhost:8080/bodgeit/basket.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js/util.js ](http://localhost:8080/bodgeit/js/util.js)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/login.jsp ](http://localhost:8080/bodgeit/login.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Ftypeid=5 ](http://localhost:8080/bodgeit/product.jsp%3Ftypeid=5)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/search.jsp ](http://localhost:8080/bodgeit/search.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/robots.txt ](http://localhost:8080/robots.txt)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/sitemap.xml ](http://localhost:8080/sitemap.xml)
  * Method: `GET`
  * Evidence: ``

Instances: 11

### Solution

Ensure that your web server, application server, load balancer, etc. is configured to set the Feature-Policy header.

### Reference


* [ https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Feature-Policy ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Feature-Policy)
* [ https://developers.google.com/web/updates/2018/06/feature-policy ](https://developers.google.com/web/updates/2018/06/feature-policy)
* [ https://scotthelme.co.uk/a-new-security-header-feature-policy/ ](https://scotthelme.co.uk/a-new-security-header-feature-policy/)
* [ https://w3c.github.io/webappsec-feature-policy/ ](https://w3c.github.io/webappsec-feature-policy/)
* [ https://www.smashingmagazine.com/2018/12/feature-policy/ ](https://www.smashingmagazine.com/2018/12/feature-policy/)


#### CWE Id: [ 16 ](https://cwe.mitre.org/data/definitions/16.html)


#### WASC Id: 15


### [ In Page Banner Information Leak ](https://www.zaproxy.org/docs/alerts/10009/)



##### Low (High)

### Description

The server returned a version banner string in the response content. Such information leaks may allow attackers to further target specific issues impacting the product and version in use.

* URL: [ http://localhost:8080/bodgeit/js/ ](http://localhost:8080/bodgeit/js/)
  * Method: `GET`
  * Evidence: `Tomcat/9.0.36`
* URL: [ http://localhost:8080/robots.txt ](http://localhost:8080/robots.txt)
  * Method: `GET`
  * Evidence: `Tomcat/9.0.36`
* URL: [ http://localhost:8080/sitemap.xml ](http://localhost:8080/sitemap.xml)
  * Method: `GET`
  * Evidence: `Tomcat/9.0.36`

Instances: 3

### Solution

Configure the server to prevent such information leaks. For example:
Under Tomcat this is done via the "server" directive and implementation of custom error pages.
Under Apache this is done via the "ServerSignature" and "ServerTokens" directives.

### Reference


* [ https://owasp.org/www-project-web-security-testing-guide/v41/4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/ ](https://owasp.org/www-project-web-security-testing-guide/v41/4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/)


#### CWE Id: [ 200 ](https://cwe.mitre.org/data/definitions/200.html)


#### WASC Id: 13


### [ Incomplete or No Cache-control and Pragma HTTP Header Set ](https://www.zaproxy.org/docs/alerts/10015/)



##### Low (Medium)

### Description

The cache-control and pragma HTTP header have not been set properly or are missing allowing the browser and proxies to cache content.

* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr-fxa/changeset%3F_expected=1614634069929 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr-fxa/changeset%3F_expected=1614634069929)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr/changeset%3F_expected=1618847843566 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr/changeset%3F_expected=1618847843566)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/message-groups/changeset%3F_expected=1595616291726 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/message-groups/changeset%3F_expected=1595616291726)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr&bucket=main ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr&bucket=main)
  * Method: `GET`
  * Evidence: `max-age=60`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr-fxa&bucket=main ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr-fxa&bucket=main)
  * Method: `GET`
  * Evidence: `max-age=60`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=message-groups&bucket=main ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=message-groups&bucket=main)
  * Method: `GET`
  * Evidence: `max-age=60`
* URL: [ https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30 ](https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30)
  * Method: `GET`
  * Evidence: `s-maxage=900,public`
* URL: [ https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30 ](https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30)
  * Method: `GET`
  * Evidence: `cache`
* URL: [ https://spocs.getpocket.com/spocs ](https://spocs.getpocket.com/spocs)
  * Method: `POST`
  * Evidence: ``

Instances: 9

### Solution

Whenever possible ensure the cache-control HTTP header is set with no-cache, no-store, must-revalidate; and that the pragma HTTP header is set with no-cache.

### Reference


* [ https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#web-content-caching ](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#web-content-caching)


#### CWE Id: [ 525 ](https://cwe.mitre.org/data/definitions/525.html)


#### WASC Id: 13


### [ Insufficient Site Isolation Against Spectre Vulnerability ](https://www.zaproxy.org/docs/alerts/90004/)



##### Low (Medium)

### Description

Cross-Origin-Resource-Policy header is an opt-in header designed to counter side-channels attacks like Spectre. Resource should be specifically set as shareable amongst different origins.

* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``

Instances: 9

### Solution

Ensure that the application/web server sets the Cross-Origin-Resource-Policy header appropriately, and that it sets the Cross-Origin-Resource-Policy header to 'same-origin' for all web pages.
'same-site' is considered as less secured and should be avoided.
If resources must be shared, set the header to 'cross-origin'.
If possible, ensure that the end user uses a standards-compliant and modern web browser that supports the Cross-Origin-Resource-Policy header (https://caniuse.com/mdn-http_headers_cross-origin-resource-policy).

### Reference


* [ https://developer.mozilla.org/en-US/docs/Web/HTTP/Cross-Origin_Resource_Policy_(CORP) ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cross-Origin_Resource_Policy_(CORP))


#### CWE Id: [ 16 ](https://cwe.mitre.org/data/definitions/16.html)


#### WASC Id: 14


### [ Server Leaks Version Information via "Server" HTTP Response Header Field ](https://www.zaproxy.org/docs/alerts/10036/)



##### Low (High)

### Description

The web/application server is leaking version information via the "Server" HTTP response header. Access to such information may facilitate attackers identifying other vulnerabilities your web/application server is subject to.

* URL: [ https://content-signature-2.cdn.mozilla.net/chains/remote-settings.content-signature.mozilla.org-2021-05-22-15-04-15.chain ](https://content-signature-2.cdn.mozilla.net/chains/remote-settings.content-signature.mozilla.org-2021-05-22-15-04-15.chain)
  * Method: `GET`
  * Evidence: `AmazonS3`
* URL: [ https://snippets.cdn.mozilla.net/6/Firefox/87.0/20210318103112/Darwin_x86_64-gcc3/en-GB/release/Darwin%252019.6.0/default/default/ ](https://snippets.cdn.mozilla.net/6/Firefox/87.0/20210318103112/Darwin_x86_64-gcc3/en-GB/release/Darwin%252019.6.0/default/default/)
  * Method: `GET`
  * Evidence: `meinheld/1.0.2`
* URL: [ https://snippets.cdn.mozilla.net/us-west/bundles-pregen/Firefox/en-gb/default.json ](https://snippets.cdn.mozilla.net/us-west/bundles-pregen/Firefox/en-gb/default.json)
  * Method: `GET`
  * Evidence: `AmazonS3`
* URL: [ https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: `AmazonS3`
* URL: [ https://tracking-protection.cdn.mozilla.net/allow-flashallow-digest256/1490633678 ](https://tracking-protection.cdn.mozilla.net/allow-flashallow-digest256/1490633678)
  * Method: `GET`
  * Evidence: `AmazonS3`
* URL: [ https://tracking-protection.cdn.mozilla.net/analytics-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/analytics-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: `AmazonS3`
* URL: [ https://tracking-protection.cdn.mozilla.net/block-flash-digest256/1604686195 ](https://tracking-protection.cdn.mozilla.net/block-flash-digest256/1604686195)
  * Method: `GET`
  * Evidence: `AmazonS3`
* URL: [ https://tracking-protection.cdn.mozilla.net/content-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/content-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: `AmazonS3`
* URL: [ https://tracking-protection.cdn.mozilla.net/except-flashallow-digest256/1490633678 ](https://tracking-protection.cdn.mozilla.net/except-flashallow-digest256/1490633678)
  * Method: `GET`
  * Evidence: `AmazonS3`
* URL: [ https://tracking-protection.cdn.mozilla.net/google-trackwhite-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/google-trackwhite-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: `AmazonS3`
* URL: [ https://tracking-protection.cdn.mozilla.net/mozstd-trackwhite-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/mozstd-trackwhite-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: `AmazonS3`
* URL: [ https://tracking-protection.cdn.mozilla.net/social-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/social-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: `AmazonS3`

Instances: 12

### Solution

Ensure that your web server, application server, load balancer, etc. is configured to suppress the "Server" header or provide generic details.

### Reference


* [ http://httpd.apache.org/docs/current/mod/core.html#servertokens ](http://httpd.apache.org/docs/current/mod/core.html#servertokens)
* [ http://msdn.microsoft.com/en-us/library/ff648552.aspx#ht_urlscan_007 ](http://msdn.microsoft.com/en-us/library/ff648552.aspx#ht_urlscan_007)
* [ http://blogs.msdn.com/b/varunm/archive/2013/04/23/remove-unwanted-http-response-headers.aspx ](http://blogs.msdn.com/b/varunm/archive/2013/04/23/remove-unwanted-http-response-headers.aspx)
* [ http://www.troyhunt.com/2012/02/shhh-dont-let-your-response-headers.html ](http://www.troyhunt.com/2012/02/shhh-dont-let-your-response-headers.html)


#### CWE Id: [ 200 ](https://cwe.mitre.org/data/definitions/200.html)


#### WASC Id: 13


### [ Strict-Transport-Security Header Not Set ](https://www.zaproxy.org/docs/alerts/10035/)



##### Low (High)

### Description

HTTP Strict Transport Security (HSTS) is a web security policy mechanism whereby a web server declares that complying user agents (such as a web browser) are to interact with it using only secure HTTPS connections (i.e. HTTP layered over TLS/SSL). HSTS is an IETF standards track protocol and is specified in RFC 6797.

* URL: [ https://content-signature-2.cdn.mozilla.net/chains/remote-settings.content-signature.mozilla.org-2021-05-22-15-04-15.chain ](https://content-signature-2.cdn.mozilla.net/chains/remote-settings.content-signature.mozilla.org-2021-05-22-15-04-15.chain)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30 ](https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://snippets.cdn.mozilla.net/us-west/bundles-pregen/Firefox/en-gb/default.json ](https://snippets.cdn.mozilla.net/us-west/bundles-pregen/Firefox/en-gb/default.json)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/allow-flashallow-digest256/1490633678 ](https://tracking-protection.cdn.mozilla.net/allow-flashallow-digest256/1490633678)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/analytics-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/analytics-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/content-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/content-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/except-flashallow-digest256/1490633678 ](https://tracking-protection.cdn.mozilla.net/except-flashallow-digest256/1490633678)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/google-trackwhite-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/google-trackwhite-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/mozstd-trackwhite-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/mozstd-trackwhite-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/social-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/social-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``

Instances: 11

### Solution

Ensure that your web server, application server, load balancer, etc. is configured to enforce Strict-Transport-Security.

### Reference


* [ https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet.html ](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet.html)
* [ https://owasp.org/www-community/Security_Headers ](https://owasp.org/www-community/Security_Headers)
* [ http://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security ](http://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security)
* [ http://caniuse.com/stricttransportsecurity ](http://caniuse.com/stricttransportsecurity)
* [ http://tools.ietf.org/html/rfc6797 ](http://tools.ietf.org/html/rfc6797)


#### CWE Id: [ 16 ](https://cwe.mitre.org/data/definitions/16.html)


#### WASC Id: 15


### [ X-Backend-Server Header Information Leak ](https://www.zaproxy.org/docs/alerts/10039/)



##### Low (Medium)

### Description

The server is leaking information pertaining to backend systems (such as hostnames or IP addresses). Armed with this information an attacker may be able to attack other systems or more directly/efficiently attack those systems.

* URL: [ https://snippets.cdn.mozilla.net/6/Firefox/87.0/20210318103112/Darwin_x86_64-gcc3/en-GB/release/Darwin%252019.6.0/default/default/ ](https://snippets.cdn.mozilla.net/6/Firefox/87.0/20210318103112/Darwin_x86_64-gcc3/en-GB/release/Darwin%252019.6.0/default/default/)
  * Method: `GET`
  * Evidence: `frankfurt/snippets-prod/snippets-prod-b8ddb66d4-lbfmn`

Instances: 1

### Solution

Ensure that your web server, application server, load balancer, etc. is configured to suppress X-Backend-Server headers.

### Reference



#### CWE Id: [ 200 ](https://cwe.mitre.org/data/definitions/200.html)


#### WASC Id: 13


### [ X-Content-Type-Options Header Missing ](https://www.zaproxy.org/docs/alerts/10021/)



##### Low (Medium)

### Description

The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.

* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/basket.jsp ](http://localhost:8080/bodgeit/basket.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js/util.js ](http://localhost:8080/bodgeit/js/util.js)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/login.jsp ](http://localhost:8080/bodgeit/login.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Ftypeid=5 ](http://localhost:8080/bodgeit/product.jsp%3Ftypeid=5)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Ftypeid=6 ](http://localhost:8080/bodgeit/product.jsp%3Ftypeid=6)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/search.jsp ](http://localhost:8080/bodgeit/search.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/style.css ](http://localhost:8080/bodgeit/style.css)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://content-signature-2.cdn.mozilla.net/chains/remote-settings.content-signature.mozilla.org-2021-05-22-15-04-15.chain ](https://content-signature-2.cdn.mozilla.net/chains/remote-settings.content-signature.mozilla.org-2021-05-22-15-04-15.chain)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30 ](https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://snippets.cdn.mozilla.net/us-west/bundles-pregen/Firefox/en-gb/default.json ](https://snippets.cdn.mozilla.net/us-west/bundles-pregen/Firefox/en-gb/default.json)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/analytics-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/analytics-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/content-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/content-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/mozstd-trackwhite-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/mozstd-trackwhite-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/social-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/social-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://shavar.services.mozilla.com/downloads%3Fclient=navclient-auto-ffox&appver=87.0&pver=2.2 ](https://shavar.services.mozilla.com/downloads%3Fclient=navclient-auto-ffox&appver=87.0&pver=2.2)
  * Method: `POST`
  * Evidence: ``
* URL: [ https://spocs.getpocket.com/spocs ](https://spocs.getpocket.com/spocs)
  * Method: `POST`
  * Evidence: ``

Instances: 21

### Solution

Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.
If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.

### Reference


* [ http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx ](http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx)
* [ https://owasp.org/www-community/Security_Headers ](https://owasp.org/www-community/Security_Headers)


#### CWE Id: [ 16 ](https://cwe.mitre.org/data/definitions/16.html)


#### WASC Id: 15


### [ Base64 Disclosure ](https://www.zaproxy.org/docs/alerts/10094/)



##### Informational (Medium)

### Description

Base64 encoded data was disclosed by the application/web server. Note: in the interests of performance not all base64 strings in the response were analyzed individually, the entire response should be looked at by the analyst/security team/developer(s).

* URL: [ https://content-signature-2.cdn.mozilla.net/chains/remote-settings.content-signature.mozilla.org-2021-05-22-15-04-15.chain ](https://content-signature-2.cdn.mozilla.net/chains/remote-settings.content-signature.mozilla.org-2021-05-22-15-04-15.chain)
  * Method: `GET`
  * Evidence: `vSu8ryMqbQZt--Ff5gyl0VVWvg0y1fnRg0HMMokqc-cA71kKb5CHeQ==`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr-fxa/changeset%3F_expected=1614634069929 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr-fxa/changeset%3F_expected=1614634069929)
  * Method: `GET`
  * Evidence: `r6Ozx8628T4ETCFoHvBXfPVk49iHNJyedIvbHi7vrF4uMHo5gbRZXw==`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr/changeset%3F_expected=1618847843566 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr/changeset%3F_expected=1618847843566)
  * Method: `GET`
  * Evidence: `qZrRqhZlDM874uTAcZbQifH24kJ_66mFAlNeShugbo4uaWmgEjOVEg==`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/message-groups/changeset%3F_expected=1595616291726 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/message-groups/changeset%3F_expected=1595616291726)
  * Method: `GET`
  * Evidence: `KvBUQYocrL61GFdAJk9I_NqrdThkWJ2cobUvK5EHjeae0FzeuSJ_yQ==`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr&bucket=main ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr&bucket=main)
  * Method: `GET`
  * Evidence: `0cW0XigylB3Fu5T1zl-2l05mrUoCueOIoBIfL7oihnN37xDqu6-cOQ==`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr-fxa&bucket=main ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr-fxa&bucket=main)
  * Method: `GET`
  * Evidence: `aOL0yhZSPrQnXrS3NNpypD1S7zLjPLzppao71Rzo0Hvu30p0SluUhw==`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=message-groups&bucket=main ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=message-groups&bucket=main)
  * Method: `GET`
  * Evidence: `qzMcAKGhOJCf-GxYVGJF8HdMcGgpC-P2XDxz8hznkHbto4XV5vrjvw==`
* URL: [ https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30 ](https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30)
  * Method: `GET`
  * Evidence: `LIBiz3Q0guGUFhRtvVaaJ-oUkDh9plsnMKJpEgoUM_FPoJpfIkTJDg==`
* URL: [ https://snippets.cdn.mozilla.net/6/Firefox/87.0/20210318103112/Darwin_x86_64-gcc3/en-GB/release/Darwin%252019.6.0/default/default/ ](https://snippets.cdn.mozilla.net/6/Firefox/87.0/20210318103112/Darwin_x86_64-gcc3/en-GB/release/Darwin%252019.6.0/default/default/)
  * Method: `GET`
  * Evidence: `NEOdkBWTdPhV7-VbsKQGmmuLMttJystaaEPaSnYCB0IZ94EjQBGZNg==`
* URL: [ https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: `uB6l98o8fsdvR17nWc1sPGtxEpv5Juk8MLqBY-uHOVy72p7UJmJCAA==`
* URL: [ https://tracking-protection.cdn.mozilla.net/social-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/social-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: `eOcrj1riEpnZwuby23axDNF3ripePYYnK-g3Bpl0Y2Py4dHRfNk5Ng==`
* URL: [ https://spocs.getpocket.com/spocs ](https://spocs.getpocket.com/spocs)
  * Method: `POST`
  * Evidence: `net/Advertisers/c72db510aff7441c8045b71c623c4065`

Instances: 12

### Solution

Manually confirm that the Base64 data does not leak sensitive information, and that the data cannot be aggregated/used to exploit other vulnerabilities.

### Reference


* [ http://projects.webappsec.org/w/page/13246936/Information%20Leakage ](http://projects.webappsec.org/w/page/13246936/Information%20Leakage)


#### CWE Id: [ 200 ](https://cwe.mitre.org/data/definitions/200.html)


#### WASC Id: 13


### [ Charset Mismatch  ](https://www.zaproxy.org/docs/alerts/90011/)



##### Informational (Low)

### Description

This check identifies responses where the HTTP Content-Type header declares a charset different from the charset defined by the body of the HTML or XML. When there's a charset mismatch between the HTTP header and content body Web browsers can be forced into an undesirable content-sniffing mode to determine the content's correct character set.

An attacker could manipulate content on the page to be interpreted in an encoding of their choice. For example, if an attacker can control content at the beginning of the page, they could inject script using UTF-7 encoded text and manipulate some browsers into interpreting that text.

* URL: [ https://aus5.mozilla.org/update/3/SystemAddons/87.0/20210318103112/Darwin_x86_64-gcc3/en-GB/release/Darwin%252019.6.0/default/default/update.xml ](https://aus5.mozilla.org/update/3/SystemAddons/87.0/20210318103112/Darwin_x86_64-gcc3/en-GB/release/Darwin%252019.6.0/default/default/update.xml)
  * Method: `GET`
  * Evidence: ``

Instances: 1

### Solution

Force UTF-8 for all text content in both the HTTP header and meta tags in HTML or encoding declarations in XML.

### Reference


* [ http://code.google.com/p/browsersec/wiki/Part2#Character_set_handling_and_detection ](http://code.google.com/p/browsersec/wiki/Part2#Character_set_handling_and_detection)


#### CWE Id: [ 16 ](https://cwe.mitre.org/data/definitions/16.html)


#### WASC Id: 15


### [ Cookie Slack Detector ](https://www.zaproxy.org/docs/alerts/90027/)



##### Informational (Low)

### Description

Repeated GET requests: drop a different cookie each time, followed by normal request with all cookies to stabilize session, compare responses against original baseline GET. This can reveal areas where cookie based authentication/attributes are not actually enforced.

* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/admin.jsp ](http://localhost:8080/bodgeit/admin.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``

Instances: 3

### Solution



### Reference


* [ http://projects.webappsec.org/Fingerprinting ](http://projects.webappsec.org/Fingerprinting)


#### CWE Id: [ 200 ](https://cwe.mitre.org/data/definitions/200.html)


#### WASC Id: 45


### [ Information Disclosure - Suspicious Comments ](https://www.zaproxy.org/docs/alerts/10027/)



##### Informational (Medium)

### Description

The response appears to contain suspicious comments which may help an attacker. Note: Matches made within script blocks or files are against the entire content not only comments.

* URL: [ http://localhost:8080/bodgeit/js/util.js ](http://localhost:8080/bodgeit/js/util.js)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js/util.js ](http://localhost:8080/bodgeit/js/util.js)
  * Method: `GET`
  * Evidence: `from`
* URL: [ http://localhost:8080/bodgeit/js/util.js ](http://localhost:8080/bodgeit/js/util.js)
  * Method: `GET`
  * Evidence: `query`
* URL: [ http://localhost:8080/bodgeit/style.css ](http://localhost:8080/bodgeit/style.css)
  * Method: `GET`
  * Evidence: `from`
* URL: [ http://localhost:8080/bodgeit/style.css ](http://localhost:8080/bodgeit/style.css)
  * Method: `GET`
  * Evidence: `query`
* URL: [ http://localhost:8080/bodgeit ](http://localhost:8080/bodgeit)
  * Method: `GET`
  * Evidence: `admin`
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: `admin`
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: `admin`
* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: `admin`
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: `admin`
* URL: [ http://localhost:8080/bodgeit/js ](http://localhost:8080/bodgeit/js)
  * Method: `GET`
  * Evidence: `admin`
* URL: [ http://localhost:8080/bodgeit/js/util.js ](http://localhost:8080/bodgeit/js/util.js)
  * Method: `GET`
  * Evidence: `admin`
* URL: [ http://localhost:8080/bodgeit/style.css ](http://localhost:8080/bodgeit/style.css)
  * Method: `GET`
  * Evidence: `admin`
* URL: [ http://localhost:8080/robots.txt ](http://localhost:8080/robots.txt)
  * Method: `GET`
  * Evidence: `admin`
* URL: [ http://localhost:8080/sitemap.xml ](http://localhost:8080/sitemap.xml)
  * Method: `GET`
  * Evidence: `admin`

Instances: 18

### Solution

Remove all comments that return information that may help an attacker and fix any underlying problems they refer to.

### Reference



#### CWE Id: [ 200 ](https://cwe.mitre.org/data/definitions/200.html)


#### WASC Id: 13


### [ Loosely Scoped Cookie ](https://www.zaproxy.org/docs/alerts/90033/)



##### Informational (Low)

### Description

Cookies can be scoped by domain or path. This check is only concerned with domain scope.The domain scope applied to a cookie determines which domains can access it. For example, a cookie can be scoped strictly to a subdomain e.g. www.nottrusted.com, or loosely scoped to a parent domain e.g. nottrusted.com. In the latter case, any subdomain of nottrusted.com can access the cookie. Loosely scoped cookies are common in mega-applications like google.com and live.com. Cookies set from a subdomain like app.foo.bar are transmitted only to that domain by the browser. However, cookies scoped to a parent-level domain may be transmitted to the parent, or any subdomain of the parent.

* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/basket.jsp ](http://localhost:8080/bodgeit/basket.jsp)
  * Method: `GET`
  * Evidence: ``

Instances: 4

### Solution

Always scope cookies to a FQDN (Fully Qualified Domain Name).

### Reference


* [ https://tools.ietf.org/html/rfc6265#section-4.1 ](https://tools.ietf.org/html/rfc6265#section-4.1)
* [ https://owasp.org/www-project-web-security-testing-guide/v41/4-Web_Application_Security_Testing/06-Session_Management_Testing/02-Testing_for_Cookies_Attributes.html ](https://owasp.org/www-project-web-security-testing-guide/v41/4-Web_Application_Security_Testing/06-Session_Management_Testing/02-Testing_for_Cookies_Attributes.html)
* [ http://code.google.com/p/browsersec/wiki/Part2#Same-origin_policy_for_cookies ](http://code.google.com/p/browsersec/wiki/Part2#Same-origin_policy_for_cookies)


#### CWE Id: [ 565 ](https://cwe.mitre.org/data/definitions/565.html)


#### WASC Id: 15


### [ Modern Web Application ](https://www.zaproxy.org/docs/alerts/10109/)



##### Informational (Medium)

### Description

The application appears to be a modern web application. If you need to explore it automatically then the Ajax Spider may well be more effective than the standard one.

* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=1 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=1)
  * Method: `GET`
  * Evidence: `<a href="#" onclick="decQuantity();"><img src="images/130.png" alt="Decrease quantity in basket" border="0"></a>`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=10 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=10)
  * Method: `GET`
  * Evidence: `<a href="#" onclick="decQuantity();"><img src="images/130.png" alt="Decrease quantity in basket" border="0"></a>`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=15 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=15)
  * Method: `GET`
  * Evidence: `<a href="#" onclick="decQuantity();"><img src="images/130.png" alt="Decrease quantity in basket" border="0"></a>`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=19 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=19)
  * Method: `GET`
  * Evidence: `<a href="#" onclick="decQuantity();"><img src="images/130.png" alt="Decrease quantity in basket" border="0"></a>`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=2 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=2)
  * Method: `GET`
  * Evidence: `<a href="#" onclick="decQuantity();"><img src="images/130.png" alt="Decrease quantity in basket" border="0"></a>`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=22 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=22)
  * Method: `GET`
  * Evidence: `<a href="#" onclick="decQuantity();"><img src="images/130.png" alt="Decrease quantity in basket" border="0"></a>`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=28 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=28)
  * Method: `GET`
  * Evidence: `<a href="#" onclick="decQuantity();"><img src="images/130.png" alt="Decrease quantity in basket" border="0"></a>`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=3 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=3)
  * Method: `GET`
  * Evidence: `<a href="#" onclick="decQuantity();"><img src="images/130.png" alt="Decrease quantity in basket" border="0"></a>`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=31 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=31)
  * Method: `GET`
  * Evidence: `<a href="#" onclick="decQuantity();"><img src="images/130.png" alt="Decrease quantity in basket" border="0"></a>`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=4 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=4)
  * Method: `GET`
  * Evidence: `<a href="#" onclick="decQuantity();"><img src="images/130.png" alt="Decrease quantity in basket" border="0"></a>`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=5 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=5)
  * Method: `GET`
  * Evidence: `<a href="#" onclick="decQuantity();"><img src="images/130.png" alt="Decrease quantity in basket" border="0"></a>`
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=7 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=7)
  * Method: `GET`
  * Evidence: `<a href="#" onclick="decQuantity();"><img src="images/130.png" alt="Decrease quantity in basket" border="0"></a>`

Instances: 12

### Solution

This is an informational alert and so no changes are required.

### Reference





### [ Non-Storable Content ](https://www.zaproxy.org/docs/alerts/10049/)



##### Informational (Medium)

### Description

The response contents are not storable by caching components such as proxy servers. If the response does not contain sensitive, personal or user-specific information, it may benefit from being stored and cached, to improve performance.

* URL: [ http://localhost:8080/bodgeit ](http://localhost:8080/bodgeit)
  * Method: `GET`
  * Evidence: `302`
* URL: [ http://localhost:8080/bodgeit/js ](http://localhost:8080/bodgeit/js)
  * Method: `GET`
  * Evidence: `302`
* URL: [ https://location.services.mozilla.com/v1/country%3Fkey=7e40f68c-7938-4c5d-9f95-e61647c213eb ](https://location.services.mozilla.com/v1/country%3Fkey=7e40f68c-7938-4c5d-9f95-e61647c213eb)
  * Method: `GET`
  * Evidence: `no-store`

Instances: 3

### Solution

The content may be marked as storable by ensuring that the following conditions are satisfied:
The request method must be understood by the cache and defined as being cacheable ("GET", "HEAD", and "POST" are currently defined as cacheable)
The response status code must be understood by the cache (one of the 1XX, 2XX, 3XX, 4XX, or 5XX response classes are generally understood)
The "no-store" cache directive must not appear in the request or response header fields
For caching by "shared" caches such as "proxy" caches, the "private" response directive must not appear in the response
For caching by "shared" caches such as "proxy" caches, the "Authorization" header field must not appear in the request, unless the response explicitly allows it (using one of the "must-revalidate", "public", or "s-maxage" Cache-Control response directives)
In addition to the conditions above, at least one of the following conditions must also be satisfied by the response:
It must contain an "Expires" header field
It must contain a "max-age" response directive
For "shared" caches such as "proxy" caches, it must contain a "s-maxage" response directive
It must contain a "Cache Control Extension" that allows it to be cached
It must have a status code that is defined as cacheable by default (200, 203, 204, 206, 300, 301, 404, 405, 410, 414, 501).   

### Reference


* [ https://tools.ietf.org/html/rfc7234 ](https://tools.ietf.org/html/rfc7234)
* [ https://tools.ietf.org/html/rfc7231 ](https://tools.ietf.org/html/rfc7231)
* [ http://www.w3.org/Protocols/rfc2616/rfc2616-sec13.html (obsoleted by rfc7234) ](http://www.w3.org/Protocols/rfc2616/rfc2616-sec13.html (obsoleted by rfc7234))


#### CWE Id: [ 524 ](https://cwe.mitre.org/data/definitions/524.html)


#### WASC Id: 13


### [ Retrieved from Cache ](https://www.zaproxy.org/docs/alerts/10050/)



##### Informational (Medium)

### Description

The content was retrieved from a shared cache. If the response data is sensitive, personal or user-specific, this may result in sensitive information being leaked. In some cases, this may even result in a user gaining complete control of the session of another user, depending on the configuration of the caching components in use in their environment. This is primarily an issue where caching servers such as "proxy" caches are configured on the local network. This configuration is typically found in corporate or educational environments, for instance. 

* URL: [ https://content-signature-2.cdn.mozilla.net/chains/remote-settings.content-signature.mozilla.org-2021-05-22-15-04-15.chain ](https://content-signature-2.cdn.mozilla.net/chains/remote-settings.content-signature.mozilla.org-2021-05-22-15-04-15.chain)
  * Method: `GET`
  * Evidence: `Hit from cloudfront`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr-fxa/changeset%3F_expected=1614634069929 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr-fxa/changeset%3F_expected=1614634069929)
  * Method: `GET`
  * Evidence: `Hit from cloudfront`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr/changeset%3F_expected=1618847843566 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr/changeset%3F_expected=1618847843566)
  * Method: `GET`
  * Evidence: `Hit from cloudfront`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/message-groups/changeset%3F_expected=1595616291726 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/message-groups/changeset%3F_expected=1595616291726)
  * Method: `GET`
  * Evidence: `Hit from cloudfront`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr&bucket=main ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr&bucket=main)
  * Method: `GET`
  * Evidence: `Hit from cloudfront`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr-fxa&bucket=main ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr-fxa&bucket=main)
  * Method: `GET`
  * Evidence: `Hit from cloudfront`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=message-groups&bucket=main ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=message-groups&bucket=main)
  * Method: `GET`
  * Evidence: `Hit from cloudfront`
* URL: [ https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30 ](https://getpocket.cdn.mozilla.net/v3/firefox/global-recs%3Fversion=3&consumer_key=40249-e88c401e1b1f2242d9e441c4&locale_lang=en-GB&region=GB&count=30)
  * Method: `GET`
  * Evidence: `Age: 143`
* URL: [ https://snippets.cdn.mozilla.net/6/Firefox/87.0/20210318103112/Darwin_x86_64-gcc3/en-GB/release/Darwin%252019.6.0/default/default/ ](https://snippets.cdn.mozilla.net/6/Firefox/87.0/20210318103112/Darwin_x86_64-gcc3/en-GB/release/Darwin%252019.6.0/default/default/)
  * Method: `GET`
  * Evidence: `Hit from cloudfront`
* URL: [ https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: `Hit from cloudfront`
* URL: [ https://tracking-protection.cdn.mozilla.net/social-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/social-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: `Hit from cloudfront`

Instances: 11

### Solution

Validate that the response does not contain sensitive, personal or user-specific information.  If it does, consider the use of the following HTTP response headers, to limit, or prevent the content being stored and retrieved from the cache by another user:
Cache-Control: no-cache, no-store, must-revalidate, private
Pragma: no-cache
Expires: 0
This configuration directs both HTTP 1.0 and HTTP 1.1 compliant caching servers to not store the response, and to not retrieve the response (without validation) from the cache, in response to a similar request.

### Reference


* [ https://tools.ietf.org/html/rfc7234 ](https://tools.ietf.org/html/rfc7234)
* [ https://tools.ietf.org/html/rfc7231 ](https://tools.ietf.org/html/rfc7231)
* [ http://www.w3.org/Protocols/rfc2616/rfc2616-sec13.html (obsoleted by rfc7234) ](http://www.w3.org/Protocols/rfc2616/rfc2616-sec13.html (obsoleted by rfc7234))




### [ Storable and Cacheable Content ](https://www.zaproxy.org/docs/alerts/10049/)



##### Informational (Medium)

### Description

The response contents are storable by caching components such as proxy servers, and may be retrieved directly from the cache, rather than from the origin server by the caching servers, in response to similar requests from other users.  If the response data is sensitive, personal or user-specific, this may result in sensitive information being leaked. In some cases, this may even result in a user gaining complete control of the session of another user, depending on the configuration of the caching components in use in their environment. This is primarily an issue where "shared" caching servers such as "proxy" caches are configured on the local network. This configuration is typically found in corporate or educational environments, for instance.

* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/about.jsp ](http://localhost:8080/bodgeit/about.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js/util.js ](http://localhost:8080/bodgeit/js/util.js)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/login.jsp ](http://localhost:8080/bodgeit/login.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/style.css ](http://localhost:8080/bodgeit/style.css)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/robots.txt ](http://localhost:8080/robots.txt)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/sitemap.xml ](http://localhost:8080/sitemap.xml)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://content-signature-2.cdn.mozilla.net/chains/remote-settings.content-signature.mozilla.org-2021-05-22-15-04-15.chain ](https://content-signature-2.cdn.mozilla.net/chains/remote-settings.content-signature.mozilla.org-2021-05-22-15-04-15.chain)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr-fxa/changeset%3F_expected=1614634069929 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr-fxa/changeset%3F_expected=1614634069929)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr/changeset%3F_expected=1618847843566 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/cfr/changeset%3F_expected=1618847843566)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/message-groups/changeset%3F_expected=1595616291726 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/message-groups/changeset%3F_expected=1595616291726)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr&bucket=main ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr&bucket=main)
  * Method: `GET`
  * Evidence: `max-age=60`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr-fxa&bucket=main ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=cfr-fxa&bucket=main)
  * Method: `GET`
  * Evidence: `max-age=60`
* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=message-groups&bucket=main ](https://firefox.settings.services.mozilla.com/v1/buckets/monitor/collections/changes/records%3Fcollection=message-groups&bucket=main)
  * Method: `GET`
  * Evidence: `max-age=60`
* URL: [ https://snippets.cdn.mozilla.net/6/Firefox/87.0/20210318103112/Darwin_x86_64-gcc3/en-GB/release/Darwin%252019.6.0/default/default/ ](https://snippets.cdn.mozilla.net/6/Firefox/87.0/20210318103112/Darwin_x86_64-gcc3/en-GB/release/Darwin%252019.6.0/default/default/)
  * Method: `GET`
  * Evidence: `max-age=86400`
* URL: [ https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/ads-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://tracking-protection.cdn.mozilla.net/social-track-digest256/87.0/1614184441 ](https://tracking-protection.cdn.mozilla.net/social-track-digest256/87.0/1614184441)
  * Method: `GET`
  * Evidence: ``
* URL: [ https://shavar.services.mozilla.com/downloads%3Fclient=navclient-auto-ffox&appver=87.0&pver=2.2 ](https://shavar.services.mozilla.com/downloads%3Fclient=navclient-auto-ffox&appver=87.0&pver=2.2)
  * Method: `POST`
  * Evidence: ``
* URL: [ https://spocs.getpocket.com/spocs ](https://spocs.getpocket.com/spocs)
  * Method: `POST`
  * Evidence: ``

Instances: 21

### Solution

Validate that the response does not contain sensitive, personal or user-specific information.  If it does, consider the use of the following HTTP response headers, to limit, or prevent the content being stored and retrieved from the cache by another user:
Cache-Control: no-cache, no-store, must-revalidate, private
Pragma: no-cache
Expires: 0
This configuration directs both HTTP 1.0 and HTTP 1.1 compliant caching servers to not store the response, and to not retrieve the response (without validation) from the cache, in response to a similar request. 

### Reference


* [ https://tools.ietf.org/html/rfc7234 ](https://tools.ietf.org/html/rfc7234)
* [ https://tools.ietf.org/html/rfc7231 ](https://tools.ietf.org/html/rfc7231)
* [ http://www.w3.org/Protocols/rfc2616/rfc2616-sec13.html (obsoleted by rfc7234) ](http://www.w3.org/Protocols/rfc2616/rfc2616-sec13.html (obsoleted by rfc7234))


#### CWE Id: [ 524 ](https://cwe.mitre.org/data/definitions/524.html)


#### WASC Id: 13


### [ Timestamp Disclosure - Unix ](https://www.zaproxy.org/docs/alerts/10096/)



##### Informational (Low)

### Description

A timestamp was disclosed by the application/web server - Unix

* URL: [ https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/message-groups/changeset%3F_expected=1595616291726 ](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/message-groups/changeset%3F_expected=1595616291726)
  * Method: `GET`
  * Evidence: `86400000`
* URL: [ https://shavar.services.mozilla.com/downloads%3Fclient=navclient-auto-ffox&appver=87.0&pver=2.2 ](https://shavar.services.mozilla.com/downloads%3Fclient=navclient-auto-ffox&appver=87.0&pver=2.2)
  * Method: `POST`
  * Evidence: `1490633678`
* URL: [ https://shavar.services.mozilla.com/downloads%3Fclient=navclient-auto-ffox&appver=87.0&pver=2.2 ](https://shavar.services.mozilla.com/downloads%3Fclient=navclient-auto-ffox&appver=87.0&pver=2.2)
  * Method: `POST`
  * Evidence: `1517935265`
* URL: [ https://shavar.services.mozilla.com/downloads%3Fclient=navclient-auto-ffox&appver=87.0&pver=2.2 ](https://shavar.services.mozilla.com/downloads%3Fclient=navclient-auto-ffox&appver=87.0&pver=2.2)
  * Method: `POST`
  * Evidence: `1604686195`
* URL: [ https://shavar.services.mozilla.com/downloads%3Fclient=navclient-auto-ffox&appver=87.0&pver=2.2 ](https://shavar.services.mozilla.com/downloads%3Fclient=navclient-auto-ffox&appver=87.0&pver=2.2)
  * Method: `POST`
  * Evidence: `1614184441`
* URL: [ https://spocs.getpocket.com/spocs ](https://spocs.getpocket.com/spocs)
  * Method: `POST`
  * Evidence: `12733833`
* URL: [ https://spocs.getpocket.com/spocs ](https://spocs.getpocket.com/spocs)
  * Method: `POST`
  * Evidence: `20958798`

Instances: 7

### Solution

Manually confirm that the timestamp data is not sensitive, and that the data cannot be aggregated to disclose exploitable patterns.

### Reference


* [ http://projects.webappsec.org/w/page/13246936/Information%20Leakage ](http://projects.webappsec.org/w/page/13246936/Information%20Leakage)


#### CWE Id: [ 200 ](https://cwe.mitre.org/data/definitions/200.html)


#### WASC Id: 13


### [ User Agent Fuzzer ](https://www.zaproxy.org/docs/alerts/10104/)



##### Informational (Medium)

### Description

Check for differences in response based on fuzzed User Agent (eg. mobile sites, access as a Search Engine Crawler). Compares the response statuscode and the hashcode of the response body with the original response.

* URL: [ http://localhost:8080/bodgeit ](http://localhost:8080/bodgeit)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit ](http://localhost:8080/bodgeit)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit ](http://localhost:8080/bodgeit)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit ](http://localhost:8080/bodgeit)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit ](http://localhost:8080/bodgeit)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit ](http://localhost:8080/bodgeit)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit ](http://localhost:8080/bodgeit)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/admin.jsp ](http://localhost:8080/bodgeit/admin.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/admin.jsp ](http://localhost:8080/bodgeit/admin.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/admin.jsp ](http://localhost:8080/bodgeit/admin.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/admin.jsp ](http://localhost:8080/bodgeit/admin.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/admin.jsp ](http://localhost:8080/bodgeit/admin.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/admin.jsp ](http://localhost:8080/bodgeit/admin.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/admin.jsp ](http://localhost:8080/bodgeit/admin.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/contact.jsp ](http://localhost:8080/bodgeit/contact.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/home.jsp ](http://localhost:8080/bodgeit/home.jsp)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js ](http://localhost:8080/bodgeit/js)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js ](http://localhost:8080/bodgeit/js)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js ](http://localhost:8080/bodgeit/js)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js ](http://localhost:8080/bodgeit/js)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js ](http://localhost:8080/bodgeit/js)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js ](http://localhost:8080/bodgeit/js)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/js ](http://localhost:8080/bodgeit/js)
  * Method: `GET`
  * Evidence: ``

Instances: 42

### Solution



### Reference


* [ https://owasp.org/wstg ](https://owasp.org/wstg)




### [ User Controllable HTML Element Attribute (Potential XSS) ](https://www.zaproxy.org/docs/alerts/10031/)



##### Informational (Low)

### Description

This check looks at user-supplied input in query string parameters and POST data to identify where certain HTML attribute values might be controlled. This provides hot-spot detection for XSS (cross-site scripting) that will require further review by a security analyst to determine exploitability.

* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=10 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=10)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=10 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=10)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=15 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=15)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=16 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=16)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=16 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=16)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=19 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=19)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=22 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=22)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=28 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=28)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=31 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=31)
  * Method: `GET`
  * Evidence: ``
* URL: [ http://localhost:8080/bodgeit/product.jsp%3Fprodid=32 ](http://localhost:8080/bodgeit/product.jsp%3Fprodid=32)
  * Method: `GET`
  * Evidence: ``

Instances: 10

### Solution

Validate all input and sanitize output it before writing to any HTML attributes.

### Reference


* [ http://websecuritytool.codeplex.com/wikipage?title=Checks#user-controlled-html-attribute ](http://websecuritytool.codeplex.com/wikipage?title=Checks#user-controlled-html-attribute)


#### CWE Id: [ 20 ](https://cwe.mitre.org/data/definitions/20.html)


#### WASC Id: 20



### This is a test


##### 				False Positives: (False Positive)

### Description



* URL: [ http://localhost:8080/bodgeit/ ](http://localhost:8080/bodgeit/)
  * Method: `GET`
  * Evidence: ``

Instances: 1

### Solution



### Reference






