
#ZAP Scanning Report




##Summary of Alerts

| Risk Level | Number of Alerts |
| --- | --- |
| High | 2 |
| Medium | 7 |
| Low | 8 |
| Informational | 3 |

##Alert Detail


  
  
  
### SQL Injection
##### High (Medium)
  
  
  
  
#### Description
<p>SQL injection may be possible.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `productid`
  
  
  * Attack: `5-2`
  
  
  
  
Instances: 1
  
### Solution
<p>Do not trust client side input, even if there is client side validation in place.  </p><p>In general, type check all data on the server side.</p><p>If the application uses JDBC, use PreparedStatement or CallableStatement, with parameters passed by '?'</p><p>If the application uses ASP, use ADO Command Objects with strong type checking and parameterized queries.</p><p>If database Stored Procedures can be used, use them.</p><p>Do *not* concatenate strings into queries in the stored procedure, or use 'exec', 'exec immediate', or equivalent functionality!</p><p>Do not create dynamic SQL queries using simple string concatenation.</p><p>Escape all data received from the client.</p><p>Apply a 'whitelist' of allowed characters, or a 'blacklist' of disallowed characters in user input.</p><p>Apply the principle of least privilege by using the least privileged database user possible.</p><p>In particular, avoid using the 'sa' or 'db-owner' database users. This does not eliminate SQL injection, but minimizes its impact.</p><p>Grant the minimum database access that is necessary for the application.</p>
  
### Other information
<p>The original page results were successfully replicated using the expression [5-2] as the parameter value</p><p>The parameter value being modified was NOT stripped from the HTML output for the purposes of the comparison</p>
  
### Reference
<p>https://www.owasp.org/index.php/Top_10_2010-A1</p><p>https://www.owasp.org/index.php/SQL_Injection_Prevention_Cheat_Sheet</p>
  
#### CWE Id : 89
  
#### WASC Id : 19

  
  
  
### Cross Site Scripting (Reflected)
##### High (Medium)
  
  
  
  
#### Description
<p>Cross-site Scripting (XSS) is an attack technique that involves echoing attacker-supplied code into a user's browser instance. A browser instance can be a standard web browser client, or a browser object embedded in a software product such as the browser within WinAmp, an RSS reader, or an email client. The code itself is usually written in HTML/JavaScript, but may also extend to VBScript, ActiveX, Java, Flash, or any other browser-supported technology.</p><p>When an attacker gets a user's browser to execute his/her code, the code will run within the security context (or zone) of the hosting web site. With this level of privilege, the code has the ability to read, modify and transmit any sensitive data accessible by the browser. A Cross-site Scripted user could have his/her account hijacked (cookie theft), their browser redirected to another location, or possibly shown fraudulent content delivered by the web site they are visiting. Cross-site Scripting attacks essentially compromise the trust relationship between a user and the web site. Applications utilizing browser object instances which load content from the file system may execute code under the local machine zone allowing for system compromise.</p><p></p><p>There are three types of Cross-site Scripting attacks: non-persistent, persistent and DOM-based.</p><p>Non-persistent attacks and DOM-based attacks require a user to either visit a specially crafted link laced with malicious code, or visit a malicious web page containing a web form, which when posted to the vulnerable site, will mount the attack. Using a malicious form will oftentimes take place when the vulnerable resource only accepts HTTP POST requests. In such a case, the form can be submitted automatically, without the victim's knowledge (e.g. by using JavaScript). Upon clicking on the malicious link or submitting the malicious form, the XSS payload will get echoed back and will get interpreted by the user's browser and execute. Another technique to send almost arbitrary requests (GET and POST) is by using an embedded client, such as Adobe Flash.</p><p>Persistent attacks occur when the malicious code is submitted to a web site where it's stored for a period of time. Examples of an attacker's favorite targets often include message board posts, web mail messages, and web chat software. The unsuspecting user is not required to interact with any additional site/link (e.g. an attacker site or a malicious link sent via email), just simply view the web page containing the code.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/search.jsp?q=%3C%2Ffont%3E%3Cscript%3Ealert%281%29%3B%3C%2Fscript%3E%3Cfont%3E](http://localhost:8080/bodgeit/search.jsp?q=%3C%2Ffont%3E%3Cscript%3Ealert%281%29%3B%3C%2Fscript%3E%3Cfont%3E)
  
  
  * Method: `GET`
  
  
  * Parameter: `q`
  
  
  * Attack: `</font><script>alert(1);</script><font>`
  
  
  * Evidence: `</font><script>alert(1);</script><font>`
  
  
  
  
Instances: 1
  
### Solution
<p>Phase: Architecture and Design</p><p>Use a vetted library or framework that does not allow this weakness to occur or provides constructs that make this weakness easier to avoid.</p><p>Examples of libraries and frameworks that make it easier to generate properly encoded output include Microsoft's Anti-XSS library, the OWASP ESAPI Encoding module, and Apache Wicket.</p><p></p><p>Phases: Implementation; Architecture and Design</p><p>Understand the context in which your data will be used and the encoding that will be expected. This is especially important when transmitting data between different components, or when generating outputs that can contain multiple encodings at the same time, such as web pages or multi-part mail messages. Study all expected communication protocols and data representations to determine the required encoding strategies.</p><p>For any data that will be output to another web page, especially any data that was received from external inputs, use the appropriate encoding on all non-alphanumeric characters.</p><p>Consult the XSS Prevention Cheat Sheet for more details on the types of encoding and escaping that are needed.</p><p></p><p>Phase: Architecture and Design</p><p>For any security checks that are performed on the client side, ensure that these checks are duplicated on the server side, in order to avoid CWE-602. Attackers can bypass the client-side checks by modifying values after the checks have been performed, or by changing the client to remove the client-side checks entirely. Then, these modified values would be submitted to the server.</p><p></p><p>If available, use structured mechanisms that automatically enforce the separation between data and code. These mechanisms may be able to provide the relevant quoting, encoding, and validation automatically, instead of relying on the developer to provide this capability at every point where output is generated.</p><p></p><p>Phase: Implementation</p><p>For every web page that is generated, use and specify a character encoding such as ISO-8859-1 or UTF-8. When an encoding is not specified, the web browser may choose a different encoding by guessing which encoding is actually being used by the web page. This can cause the web browser to treat certain sequences as special, opening up the client to subtle XSS attacks. See CWE-116 for more mitigations related to encoding/escaping.</p><p></p><p>To help mitigate XSS attacks against the user's session cookie, set the session cookie to be HttpOnly. In browsers that support the HttpOnly feature (such as more recent versions of Internet Explorer and Firefox), this attribute can prevent the user's session cookie from being accessible to malicious client-side scripts that use document.cookie. This is not a complete solution, since HttpOnly is not supported by all browsers. More importantly, XMLHTTPRequest and other powerful browser technologies provide read access to HTTP headers, including the Set-Cookie header in which the HttpOnly flag is set.</p><p></p><p>Assume all input is malicious. Use an "accept known good" input validation strategy, i.e., use a whitelist of acceptable inputs that strictly conform to specifications. Reject any input that does not strictly conform to specifications, or transform it into something that does. Do not rely exclusively on looking for malicious or malformed inputs (i.e., do not rely on a blacklist). However, blacklists can be useful for detecting potential attacks or determining which inputs are so malformed that they should be rejected outright.</p><p></p><p>When performing input validation, consider all potentially relevant properties, including length, type of input, the full range of acceptable values, missing or extra inputs, syntax, consistency across related fields, and conformance to business rules. As an example of business rule logic, "boat" may be syntactically valid because it only contains alphanumeric characters, but it is not valid if you are expecting colors such as "red" or "blue."</p><p></p><p>Ensure that you perform input validation at well-defined interfaces within the application. This will help protect the application even if a component is reused or moved elsewhere.</p>
  
### Reference
<p>http://projects.webappsec.org/Cross-Site-Scripting</p><p>http://cwe.mitre.org/data/definitions/79.html</p>
  
#### CWE Id : 79
  
#### WASC Id : 8

  
  
  
### Format String Error
##### Medium (Medium)
  
  
  
  
#### Description
<p>A Format String error occurs when the submitted data of an input string is evaluated as a command by the application. </p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `description`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_10`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_25`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_27`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_24`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_13`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_11`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `price`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_9`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_15`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_23`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_21`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_2`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_1`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_12`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_16`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_19`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `q`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_14`
  
  
  * Attack: `ZAP`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_30`
  
  
  * Attack: `ZAP`
  
  
  
  
Instances: 35
  
### Solution
<p>Rewrite the background program using proper deletion of bad character strings.  This will require a recompile of the background executable.</p>
  
### Other information
<p>Potential Format String Error.  The script closed the connection on a /%s</p>
  
### Reference
<p>https://www.owasp.org/index.php/Format_string_attack</p>
  
#### CWE Id : 134
  
#### WASC Id : 6

  
  
  
### X-Frame-Options Header Not Set
##### Medium (Medium)
  
  
  
  
#### Description
<p>X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/style.css](http://localhost:8080/bodgeit/style.css)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=3](http://localhost:8080/bodgeit/product.jsp?prodid=3)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=2](http://localhost:8080/bodgeit/product.jsp?prodid=2)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/sitemap.xml](http://localhost:8080/sitemap.xml)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=5](http://localhost:8080/bodgeit/product.jsp?prodid=5)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=1](http://localhost:8080/bodgeit/product.jsp?typeid=1)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=4](http://localhost:8080/bodgeit/product.jsp?prodid=4)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/about.jsp](http://localhost:8080/bodgeit/about.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=7](http://localhost:8080/bodgeit/product.jsp?prodid=7)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/search.jsp?q=ZAP](http://localhost:8080/bodgeit/search.jsp?q=ZAP)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/search.jsp](http://localhost:8080/bodgeit/search.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp](http://localhost:8080/bodgeit/contact.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/register.jsp](http://localhost:8080/bodgeit/register.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=6](http://localhost:8080/bodgeit/product.jsp?prodid=6)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/score.jsp](http://localhost:8080/bodgeit/score.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=9](http://localhost:8080/bodgeit/product.jsp?prodid=9)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=8](http://localhost:8080/bodgeit/product.jsp?prodid=8)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=6](http://localhost:8080/bodgeit/product.jsp?typeid=6)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=7](http://localhost:8080/bodgeit/product.jsp?typeid=7)
  
  
  * Method: `GET`
  
  
  
  
Instances: 62
  
### Solution
<p>Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).</p>
  
### Other information
<p>At "High" threshold this scanner will not alert on client or server error responses.</p>
  
### Reference
<p>http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx</p>

  
  
  
### Buffer Overflow
##### Medium (Medium)
  
  
  
  
#### Description
<p>Buffer overflow errors are characterized by the overwriting of memory spaces of the background web process, which should have never been modified intentionally or unintentionally. Overwriting values of the IP (Instruction Pointer), BP (Base Pointer) and other registers causes exceptions, segmentation faults, and other process errors to occur. Usually these errors end execution of the application in an unexpected way. </p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_15`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2133
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_11`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2133
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_17`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2133
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `q`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/advanced.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2102
Referer: http://localhost:8080/bodgeit/advanced.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `product`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/advanced.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2143
Referer: http://localhost:8080/bodgeit/advanced.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `query`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/advanced.jsp?query=ajArKxFoxIXhniGKBCJELxuUwpAbKcYpVekjPsMuKyqKExrgYlAQlcEEbEYexSbnhUqRbLNsVajsnDIyfqYQFytKDSopKJNNBdubOwKwbNLGYjTIpmIhtiuiSDwxffsQaFMkOkObdGmwAvQwYHyEqZLpLuDChNrRvOyKhTjtDWoMHQJQCeHycrwAFMuiXLIxYvJgPsDqwgANPHqZgDSGBfpCjiAySpQSHLVyBeXWffVeULXpRNOdAsLYCDIYAIVuTxYDAXfHncMWBZGxxtNMZHnsKvukynsWAsBnBGjcSqLvoRrWQdEMKWZQRneKhCfOooljoEWbRXgqMtlYDQSotfKrrewlEAqomFFtusHIaAoRuWVNCvulYgFIFTysmjRQvdnRkNdFIdfprjxJsIHhrAQhlPKxWoBHnnhymdFWLPTcQWeuWscVXSwwfVfNLQldrcUZlQMOJUoLSgEfqMCLPTgXApAgpyCNWcNlglDGnJWwwlgAkCSMjdrTFpjiAqnrwLslfMJeBRhkStrJNyFJlrjGVgvJskxpIRFcBTYOjYmDFhkGKFShEigXwxrGxWfegKdZloQmreoHccfnEsMddDkhKPxDcKvXRwKSSpdsGbkpREXXQDdFcQjGXBtVbwQZpivEOuvXlyuqTWmlaZJaNeMgyTIBZQSBTxPaOeiQOyVBuSiGXbYAOWHXRBUftTakblVRilDJqkalDwupmvpPawbRPiVwVUOmMqAUBowYDCNRlbqgURAPvlRPvomFruAuoIJPAMbOGUqbLELJGaktkEJlBnHKaewTWlTdxtfMDmvDaABwXiQmoLBEcDRayaDjnJargtwxjoODSjWwDqAZWXBYYbIfgEsuXSdpvhoHosRNrEafHQsdeClttJepaJquLJRxFVHwDlCdLfsqifKBUmkjRlEXPrHsQaLkJlsmyAqgHepOUAflovnIicjWKMNjkiaaOFZcJPLulwLfANXEseKELrKSumFWnCWfmQkPgJoQcnOwduUVAKxmodDPUGCsPeNudTbRHRKkNhIhbggXLnRhwHMbMLsiJjPrsKXMmxBPIqbkGyRhUiVhUHTeFJQkMymasnbCfSxfWYeRNKxDyjHYoCGqDwtvbPZwSbRKlvNNhkbWkjauLbeMEskpfASwktcXVunGZNZyEhaVFtVEICxJwRBKDiJvtrSpfNSIepCChFTUfdsRuOhoyDqiHbrQZQZdPtAREHoFeDihcaYpeEpvDKaAIbJqpHceryQWfAdYRWPHFuEYdSVjJDmbjpxVGxenVpBMTgBFjpVdLPjgFoPivqUXKpFVsQwBLogZwpNlVpBfbfVCpruPkZLhyZnTZDfLMxVaRXlIXYfrckDmwZMvHPRlutggGhaexGQVbKqPNgFecUwsHgYHKRKqlSQMhrffEhhEVgDGYEZWkypOZMRQVFfhGdIBvYShdlEyZyqNGsVfSaNvVYgGkLyCncjhaYyOxxXwIgKVXjDiyHBKHimBXdglOYWXhfRVClWBiqCoQGUcJTWamhxHRHUxNeraqBMdXEZvXRLiUBPNGjTqyQdwOnlnVhEIjPYIlIeNhhPnkwjbBrvRrMHXLIpJQywYZjtiOhEkYNSpuZdlWBpdPDLbYZeNUFtsuvGsjmyZFXIaajUCXVeYCxiPOmohwPRHpSqbsGfTFfvMevaZBBPSsuXwqBjZsRPvwMKZnSoGZTLImVuHCIDnmVvuKCYVaflIGUMgOHGdlQFRbFZnurydLVXBrPbogVEmBXSxrDpXnQafxTdADChKyrQVJlJEXKYpHiuKBtgsVPrBArgRvCMpnaGENBxJKAwEhjDDWrtCATkZAdcGyNtsuxcQCDZpXsmSBchhITdfGDrqfreWxOdJSQvrePxykwnlEFejMtsyKZQEDARZSMiIZIhsRsqXcssSgFqDApRcmRLfEhZAKIJXGolGTUVpWOiyRXVQMvYiNgkOHLJHyasCEgiuwpqrLeKDcuCaSBilaTmcGQvyUbkdcBkcmGbRhVXaFQEGfkxGQGdIAXvOcjYkMTfUFfSHljjPyWJrIKKjemuuLMWbdIRhHIeIUIGhtWRAGEhKMpjZlGnYbEypUiZk HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2
Referer: http://localhost:8080/bodgeit/advanced.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_16`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2146
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_26`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2133
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2131
Referer: http://localhost:8080/bodgeit/product.jsp?prodid=3
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_14`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2133
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_10`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2146
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_28`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2147
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_23`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2147
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_1`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2132
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_13`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2133
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_2`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2132
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_12`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2133
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_31`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2133
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_18`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2133
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `quantity_25`
  
  
  * Attack: `POST http://localhost:8080/bodgeit/basket.jsp HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0
Pragma: no-cache
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
Content-Length: 2147
Referer: http://localhost:8080/bodgeit/basket.jsp
Host: localhost:8080

`
  
  
  
  
Instances: 36
  
### Solution
<p>Rewrite the background program using proper return length checking.  This will require a recompile of the background executable.</p>
  
### Other information
<p>Potential Buffer Overflow.  The script closed the connection and threw a 500 Internal Server Error</p>
  
### Reference
<p>https://www.owasp.org/index.php/Buffer_overflow_attack</p>
  
#### CWE Id : 120
  
#### WASC Id : 7

  
  
  
### Example Passive Scanner: Denial of Service
##### Medium (Medium)
  
  
  
  
#### Description
<p>Denial of Service (DoS) is an attack technique with the intent of preventing a web site from serving normal user activity. DoS attacks, which are easily normally applied to the network layer, are also possible at the application layer. These malicious attacks can succeed by starving a system of critical resources, vulnerability exploit, or abuse of functionality.</p><p></p><p>Many times DoS attacks will attempt to consume all of a web site's available system resources such as: CPU, memory, disk space etc. When any one of these critical resources reach full utilization, the web site will normally be inaccessible.</p><p></p><p>As today's web application environments include a web server, database server and an authentication server, DoS at the application layer may target each of these independent components. Unlike DoS at the network layer, where a large number of connection attempts are required, DoS at the application layer is a much simpler task to perform.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=17](http://localhost:8080/bodgeit/product.jsp?prodid=17)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.6348328989514952&comments&null](http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.6348328989514952&comments&null)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=8](http://localhost:8080/bodgeit/product.jsp?prodid=8)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/login.jsp](http://localhost:8080/bodgeit/login.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/login.jsp](http://localhost:8080/bodgeit/login.jsp)
  
  
  * Method: `POST`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=3](http://localhost:8080/bodgeit/product.jsp?typeid=3)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=5](http://localhost:8080/bodgeit/product.jsp?typeid=5)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=30](http://localhost:8080/bodgeit/product.jsp?prodid=30)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.16928314968163027&comments&null](http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.16928314968163027&comments&null)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=26](http://localhost:8080/bodgeit/product.jsp?prodid=26)
  
  
  * Method: `GET`
  
  
  
  
Instances: 12
  
### Solution
<p>Phase: Architecture and Design</p><p></p><p>Design throttling mechanisms into the system architecture. The best protection is to limit the amount of resources that an unauthorized user can cause to be expended. A strong authentication and access control model will help prevent such attacks from occurring in the first place. The login application should be protected against DoS attacks as much as possible. Limiting the database access, perhaps by caching result sets, can help minimize the resources expended. To further limit the potential for a DoS attack, consider tracking the rate of requests received from users and blocking requests that exceed a defined rate threshold.</p><p></p><p>Mitigation of resource exhaustion attacks requires that the target system either:</p><p>      recognizes the attack and denies that user further access for a given amount of time, or</p><p>      uniformly throttles all requests in order to make it more difficult to consume resources more quickly than they can again be freed. </p><p></p><p>The first of these solutions is an issue in itself though, since it may allow attackers to prevent the use of the system by a particular valid user. If the attacker impersonates the valid user, he may be able to prevent the user from accessing the server in question.</p><p></p><p>The second solution is simply difficult to effectively institute -- and even when properly done, it does not provide a full solution. It simply makes the attack require more resources on the part of the attacker.</p><p></p><p>Ensure that protocols have specific limits of scale placed on them.</p><p></p><p>Phase: Implementation</p><p>Ensure that all failures in resource allocation place the system into a safe posture.</p>
  
### Reference
<p>http://projects.webappsec.org/Denial-of-Service</p><p>http://cwe.mitre.org/data/definitions/400.html</p>

  
  
  
### Application Error Disclosure
##### Medium (Medium)
  
  
  
  
#### Description
<p>This page contains an error/warning message that may disclose sensitive information like the location of the file that produced the unhandled exception. This information can be used to launch further attacks against the web application. The alert could be a false positive if the error message is found inside a documentation page.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `N/A`
  
  
  * Evidence: `HTTP 500 Internal server error`
  
  
  
  
Instances: 1
  
### Solution
<p>Review the source code of this page. Implement custom error pages. Consider implementing a mechanism to provide a unique error reference/identifier to the client (browser) while logging the details on the server side and not exposing them to the user.</p>
  
### Reference
<p></p>
  
#### CWE Id : 200
  
#### WASC Id : 13

  
  
  
### Insecure Component - Tomcat 7.0.32
##### Medium (Medium)
  
  
  
  
#### Description
<p>Based on passive analysis of the response, insecure component Tomcat 7.0.32 appears to be in use.</p><p>The highest noted CVSS rating for this product version is 6.8.</p><p>In total, 13 vulnerabilities were noted.</p><p>Some Linux distributions such as Red Hat employ the practice of retaining old version numbers when security fixes are "backported".</p><p>These cases are noted as "False Positives", but should be manually verified.  </p>
  
  
  
  
* URL: [http://localhost:8080/sitemap.xml](http://localhost:8080/sitemap.xml)
  
  
  * Method: `GET`
  
  
  * Evidence: `<html><head><title>Apache Tomcat/7.0.32 - Error report</title>`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `POST`
  
  
  * Evidence: `<html><head><title>Apache Tomcat/7.0.32 - Error report</title>`
  
  
  
  
  
* URL: [http://localhost:8080/robots.txt](http://localhost:8080/robots.txt)
  
  
  * Method: `GET`
  
  
  * Evidence: `<html><head><title>Apache Tomcat/7.0.32 - Error report</title>`
  
  
  
  
Instances: 3
  
### Solution
<p>Upgrade from Tomcat 7.0.32 to the latest stable version of the product.</p><p>Use a package manager and package management policies and procedures to manage the installed versions of software packages.</p>
  
### Other information
<p>CVE: CVE-2013-2067</p><p>CVSS: 6.8</p><p></p><p>CVE: CVE-2013-4444</p><p>CVSS: 6.8</p><p></p><p>CVE: CVE-2014-0227</p><p>CVSS: 6.4</p><p></p><p>CVE: CVE-2013-4286</p><p>CVSS: 5.8</p><p></p><p>CVE: CVE-2014-0050</p><p>CVSS: 5.0</p><p></p><p>CVE: CVE-2014-0075</p><p>CVSS: 5.0</p><p></p><p>CVE: CVE-2013-4322</p><p>CVSS: 4.3</p><p></p><p>CVE: CVE-2013-4590</p><p>CVSS: 4.3</p><p></p><p>CVE: CVE-2014-0096</p><p>CVSS: 4.3</p><p></p><p>CVE: CVE-2014-0099</p><p>CVSS: 4.3</p><p></p><p>CVE: CVE-2014-0119</p><p>CVSS: 4.3</p><p></p><p>CVE: CVE-2013-2071</p><p>CVSS: 2.6</p><p></p><p>CVE: CVE-2013-0346</p><p>CVSS: 2.1</p><p></p><p></p>
  
### Reference
<p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2013-2067</p><p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2013-4444</p><p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2014-0227</p><p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2013-4286</p><p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2014-0050</p><p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2014-0075</p><p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2013-4322</p><p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2013-4590</p><p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2014-0096</p><p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2014-0099</p><p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2014-0119</p><p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2013-2071</p><p>http://www.cvedetails.com/cve-details.php?cve_id=CVE-2013-0346</p><p></p>
  
#### CWE Id : 829

  
  
  
### HTTP Parameter Override
##### Medium (Low)
  
  
  
  
#### Description
<p>Unspecified form action: HTTP parameter override attack potentially possible.</p><p>This is a known problem with Java Servlets but other platforms may also be vulnerable.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/login.jsp](http://localhost:8080/bodgeit/login.jsp)
  
  
  * Method: `GET`
  
  
  * Evidence: `<form method="POST">`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/register.jsp](http://localhost:8080/bodgeit/register.jsp)
  
  
  * Method: `GET`
  
  
  * Evidence: `<form method="POST">`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/login.jsp](http://localhost:8080/bodgeit/login.jsp)
  
  
  * Method: `POST`
  
  
  * Evidence: `<form method="POST">`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/search.jsp](http://localhost:8080/bodgeit/search.jsp)
  
  
  * Method: `GET`
  
  
  * Evidence: `<FORM name='query' method='GET'>`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/register.jsp](http://localhost:8080/bodgeit/register.jsp)
  
  
  * Method: `POST`
  
  
  * Evidence: `<form method="POST">`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `GET`
  
  
  * Evidence: `<form id="advanced" name="advanced" method="POST" onsubmit="return validateForm(this);false;">`
  
  
  
  
Instances: 6
  
### Solution
<p>All forms must specify the action URL</p>
  
### Reference
<p>http://java.net/attachments/lists/servlet-spec/jsr340-experts/2012-06/15/OnParameterPollutionAttacks.pdf</p>

  
  
  
### Web Browser XSS Protection Not Enabled
##### Low (Medium)
  
  
  
  
#### Description
<p>Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server</p>
  
  
  
  
* URL: [http://localhost:8080/robots.txt](http://localhost:8080/robots.txt)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp](http://localhost:8080/bodgeit/contact.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=29](http://localhost:8080/bodgeit/product.jsp?prodid=29)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/style.css](http://localhost:8080/bodgeit/style.css)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=27](http://localhost:8080/bodgeit/product.jsp?prodid=27)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/](http://localhost:8080/bodgeit/)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=28](http://localhost:8080/bodgeit/product.jsp?prodid=28)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/js/util.js](http://localhost:8080/bodgeit/js/util.js)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `POST`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=30](http://localhost:8080/bodgeit/product.jsp?prodid=30)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/login.jsp](http://localhost:8080/bodgeit/login.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=20](http://localhost:8080/bodgeit/product.jsp?prodid=20)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=31](http://localhost:8080/bodgeit/product.jsp?prodid=31)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/login.jsp](http://localhost:8080/bodgeit/login.jsp)
  
  
  * Method: `POST`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=21](http://localhost:8080/bodgeit/product.jsp?prodid=21)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.16928314968163027&comments&null](http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.16928314968163027&comments&null)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=32](http://localhost:8080/bodgeit/product.jsp?prodid=32)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/about.jsp](http://localhost:8080/bodgeit/about.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=25](http://localhost:8080/bodgeit/product.jsp?prodid=25)
  
  
  * Method: `GET`
  
  
  
  
Instances: 62
  
### Solution
<p>Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.</p>
  
### Other information
<p>The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: </p><p>X-XSS-Protection: 1; mode=block</p><p>X-XSS-Protection: 1; report=http://www.example.com/xss</p><p>The following values would disable it:</p><p>X-XSS-Protection: 0</p><p>The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).</p><p>Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</p>
  
### Reference
<p>https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet</p><p>https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/</p>
  
#### CWE Id : 933
  
#### WASC Id : 14

  
  
  
### Content Security Policy (CSP) Header Not Set
##### Low (Medium)
  
  
  
  
#### Description
<p>Content Security Policy (CSP) is an added layer of security that helps to detect and mitigate certain types of attacks, including Cross Site Scripting (XSS) and data injection attacks. These attacks are used for everything from data theft to site defacement or distribution of malware. CSP provides a set of standard HTTP headers that allow website owners to declare approved sources of content that browsers should be allowed to load on that page — covered types are JavaScript, CSS, HTML frames, fonts, images and embeddable objects such as Java applets, ActiveX, audio and video files.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.16928314968163027&comments&null](http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.16928314968163027&comments&null)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.8888022663776384&comments&null](http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.8888022663776384&comments&null)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/score.jsp](http://localhost:8080/bodgeit/score.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=32](http://localhost:8080/bodgeit/product.jsp?prodid=32)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=31](http://localhost:8080/bodgeit/product.jsp?prodid=31)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/home.jsp](http://localhost:8080/bodgeit/home.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=30](http://localhost:8080/bodgeit/product.jsp?prodid=30)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=21](http://localhost:8080/bodgeit/product.jsp?prodid=21)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=20](http://localhost:8080/bodgeit/product.jsp?prodid=20)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=3](http://localhost:8080/bodgeit/product.jsp?typeid=3)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/search.jsp](http://localhost:8080/bodgeit/search.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `POST`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=4](http://localhost:8080/bodgeit/product.jsp?typeid=4)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=1](http://localhost:8080/bodgeit/product.jsp?typeid=1)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/style.css](http://localhost:8080/bodgeit/style.css)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/sitemap.xml](http://localhost:8080/sitemap.xml)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=2](http://localhost:8080/bodgeit/product.jsp?typeid=2)
  
  
  * Method: `GET`
  
  
  
  
Instances: 62
  
### Solution
<p>Ensure that your web server, application server, load balancer, etc. is configured to set all of the following Content Security Policy headers, to achieve optimal browser support: "Content-Security-Policy" for Chrome 25+, Firefox 23+ and Safari 7+, "X-Content-Security-Policy" for Firefox 4.0+ and Internet Explorer 10+, and "X-WebKit-CSP" for Chrome 14+ and Safari 6+.</p>
  
### Reference
<p>https://developer.mozilla.org/en-US/docs/Web/Security/CSP/Introducing_Content_Security_Policy</p><p>https://www.owasp.org/index.php/Content_Security_Policy</p><p>http://www.w3.org/TR/CSP/</p><p>http://w3c.github.io/webappsec/specs/content-security-policy/csp-specification.dev.html</p><p>http://www.html5rocks.com/en/tutorials/security/content-security-policy/</p><p>http://caniuse.com/#feat=contentsecuritypolicy</p><p>http://content-security-policy.com/</p>

  
  
  
### X-Content-Type-Options Header Missing
##### Low (Medium)
  
  
  
  
#### Description
<p>The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/style.css](http://localhost:8080/bodgeit/style.css)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/about.jsp](http://localhost:8080/bodgeit/about.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.6348328989514952&comments&null](http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.6348328989514952&comments&null)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.8888022663776384&comments&null](http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.8888022663776384&comments&null)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/login.jsp](http://localhost:8080/bodgeit/login.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/search.jsp](http://localhost:8080/bodgeit/search.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=1](http://localhost:8080/bodgeit/product.jsp?typeid=1)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp](http://localhost:8080/bodgeit/contact.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/register.jsp](http://localhost:8080/bodgeit/register.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=2](http://localhost:8080/bodgeit/product.jsp?typeid=2)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=3](http://localhost:8080/bodgeit/product.jsp?typeid=3)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=4](http://localhost:8080/bodgeit/product.jsp?typeid=4)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=19](http://localhost:8080/bodgeit/product.jsp?prodid=19)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=5](http://localhost:8080/bodgeit/product.jsp?typeid=5)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/sitemap.xml](http://localhost:8080/sitemap.xml)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=6](http://localhost:8080/bodgeit/product.jsp?typeid=6)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=7](http://localhost:8080/bodgeit/product.jsp?typeid=7)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=23](http://localhost:8080/bodgeit/product.jsp?prodid=23)
  
  
  * Method: `GET`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=13](http://localhost:8080/bodgeit/product.jsp?prodid=13)
  
  
  * Method: `GET`
  
  
  
  
Instances: 62
  
### Solution
<p>Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.</p><p>If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.</p>
  
### Other information
<p>This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</p><p>At "High" threshold this scanner will not alert on client or server error responses.</p>
  
### Reference
<p>http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx</p><p>https://www.owasp.org/index.php/List_of_useful_HTTP_headers</p>
  
#### WASC Id : 15

  
  
  
### Absence of Anti-CSRF Tokens
##### Low (Medium)
  
  
  
  
#### Description
<p>No Anti-CSRF tokens were found in a HTML submission form.</p><p>A cross-site request forgery is an attack that involves forcing a victim to send an HTTP request to a target destination without their knowledge or intent in order to perform an action as the victim. The underlying cause is application functionality using predictable URL/form actions in a repeatable way. The nature of the attack is that CSRF exploits the trust that a web site has for a user. By contrast, cross-site scripting (XSS) exploits the trust that a user has for a web site. Like XSS, CSRF attacks are not necessarily cross-site, but they can be. Cross-site request forgery is also known as CSRF, XSRF, one-click attack, session riding, confused deputy, and sea surf.</p><p></p><p>CSRF attacks are effective in a number of situations, including:</p><p>    * The victim has an active session on the target site.</p><p>    * The victim is authenticated via HTTP auth on the target site.</p><p>    * The victim is on the same local network as the target site.</p><p></p><p>CSRF has primarily been used to perform an action against a target site using the victim's privileges, but recent techniques have been discovered to disclose information by gaining access to the response. The risk of information disclosure is dramatically increased when the target site is vulnerable to XSS, because XSS can be used as a platform for CSRF, allowing the attack to operate within the bounds of the same-origin policy.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=9](http://localhost:8080/bodgeit/product.jsp?prodid=9)
  
  
  * Method: `GET`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=8](http://localhost:8080/bodgeit/product.jsp?prodid=8)
  
  
  * Method: `GET`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/register.jsp](http://localhost:8080/bodgeit/register.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=7](http://localhost:8080/bodgeit/product.jsp?prodid=7)
  
  
  * Method: `GET`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=6](http://localhost:8080/bodgeit/product.jsp?prodid=6)
  
  
  * Method: `GET`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=30](http://localhost:8080/bodgeit/product.jsp?prodid=30)
  
  
  * Method: `GET`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=1](http://localhost:8080/bodgeit/product.jsp?prodid=1)
  
  
  * Method: `GET`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `None. Warning only.`
  
  
  * Evidence: `None. Warning only.`
  
  
  
  
Instances: 67
  
### Solution
<p>Phase: Architecture and Design</p><p>Use a vetted library or framework that does not allow this weakness to occur or provides constructs that make this weakness easier to avoid.</p><p>For example, use anti-CSRF packages such as the OWASP CSRFGuard.</p><p></p><p>Phase: Implementation</p><p>Ensure that your application is free of cross-site scripting issues, because most CSRF defenses can be bypassed using attacker-controlled script.</p><p></p><p>Phase: Architecture and Design</p><p>Generate a unique nonce for each form, place the nonce into the form, and verify the nonce upon receipt of the form. Be sure that the nonce is not predictable (CWE-330).</p><p>Note that this can be bypassed using XSS.</p><p></p><p>Identify especially dangerous operations. When the user performs a dangerous operation, send a separate confirmation request to ensure that the user intended to perform that operation.</p><p>Note that this can be bypassed using XSS.</p><p></p><p>Use the ESAPI Session Management control.</p><p>This control includes a component for CSRF.</p><p></p><p>Do not use the GET method for any request that triggers a state change.</p><p></p><p>Phase: Implementation</p><p>Check the HTTP Referer header to see if the request originated from an expected page. This could break legitimate functionality, because users or proxies may have disabled sending the Referer for privacy reasons.</p>
  
### Other information
<p>No known Anti-CSRF tokens [anticsrf, CSRFToken, __RequestVerificationToken, csrfmiddlewaretoken, authenticity_token] were found in the following HTML forms: [Form 1: "productid" "price" "quantity" ].  </p>
  
### Reference
<p>http://projects.webappsec.org/Cross-Site-Request-Forgery</p><p>http://cwe.mitre.org/data/definitions/352.html</p>
  
#### WASC Id : 9

  
  
  
### Password Autocomplete in browser
##### Low (Medium)
  
  
  
  
#### Description
<p>AUTOCOMPLETE attribute is not disabled in HTML FORM/INPUT element containing password type input.  Passwords may be stored in browsers and retrieved.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/register.jsp](http://localhost:8080/bodgeit/register.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `input`
  
  
  * Evidence: `<input id="password1" name="password1" type="password">`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/register.jsp](http://localhost:8080/bodgeit/register.jsp)
  
  
  * Method: `GET`
  
  
  * Parameter: `input`
  
  
  * Evidence: `<input id="password2" name="password2" type="password">`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/register.jsp](http://localhost:8080/bodgeit/register.jsp)
  
  
  * Method: `GET`
  
  
  * Parameter: `input`
  
  
  * Evidence: `<input id="password1" name="password1" type="password">`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/login.jsp](http://localhost:8080/bodgeit/login.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `input`
  
  
  * Evidence: `<input id="password" name="password" type="password">`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/login.jsp](http://localhost:8080/bodgeit/login.jsp)
  
  
  * Method: `GET`
  
  
  * Parameter: `input`
  
  
  * Evidence: `<input id="password" name="password" type="password">`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/register.jsp](http://localhost:8080/bodgeit/register.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `input`
  
  
  * Evidence: `<input id="password2" name="password2" type="password">`
  
  
  
  
Instances: 6
  
### Solution
<p>Turn off AUTOCOMPLETE attribute in form or individual input elements containing password by using AUTOCOMPLETE='OFF'</p>
  
### Reference
<p>http://msdn.microsoft.com/library/default.asp?url=/workshop/author/forms/autocomplete_ovr.asp</p>
  
#### CWE Id : 525

  
  
  
### Cookie set without HttpOnly flag
##### Low (Medium)
  
  
  
  
#### Description
<p>A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13261`
  
  
  * Evidence: `b_id=13261`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13304`
  
  
  * Evidence: `b_id=13304`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13297`
  
  
  * Evidence: `b_id=13297`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13286`
  
  
  * Evidence: `b_id=13286`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13263`
  
  
  * Evidence: `b_id=13263`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13299`
  
  
  * Evidence: `b_id=13299`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13270`
  
  
  * Evidence: `b_id=13270`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13277`
  
  
  * Evidence: `b_id=13277`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13285`
  
  
  * Evidence: `b_id=13285`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13290`
  
  
  * Evidence: `b_id=13290`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13253`
  
  
  * Evidence: `b_id=13253`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13298`
  
  
  * Evidence: `b_id=13298`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13268`
  
  
  * Evidence: `b_id=13268`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13266`
  
  
  * Evidence: `b_id=13266`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13257`
  
  
  * Evidence: `b_id=13257`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13306`
  
  
  * Evidence: `b_id=13306`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13269`
  
  
  * Evidence: `b_id=13269`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13296`
  
  
  * Evidence: `b_id=13296`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13265`
  
  
  * Evidence: `b_id=13265`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `b_id=13288`
  
  
  * Evidence: `b_id=13288`
  
  
  
  
Instances: 52
  
### Solution
<p>Ensure that the HttpOnly flag is set for all cookies.</p>
  
### Reference
<p>www.owasp.org/index.php/HttpOnly</p>
  
#### WASC Id : 13

  
  
  
### Server Leaks Version Information via "Server" HTTP Response Header Field
##### Low (Medium)
  
  
  
  
#### Description
<p>The web/application server is leaking version information via the "Server" HTTP response header. Access to such information may facilitate attackers identifying other vulnerabilities your web/application server is subject to.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=2](http://localhost:8080/bodgeit/product.jsp?typeid=2)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=3](http://localhost:8080/bodgeit/product.jsp?typeid=3)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `POST`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=1](http://localhost:8080/bodgeit/product.jsp?typeid=1)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=6](http://localhost:8080/bodgeit/product.jsp?typeid=6)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=7](http://localhost:8080/bodgeit/product.jsp?typeid=7)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/about.jsp](http://localhost:8080/bodgeit/about.jsp)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=18](http://localhost:8080/bodgeit/product.jsp?prodid=18)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=4](http://localhost:8080/bodgeit/product.jsp?typeid=4)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.6348328989514952&comments&null](http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.6348328989514952&comments&null)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=19](http://localhost:8080/bodgeit/product.jsp?prodid=19)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/home.jsp](http://localhost:8080/bodgeit/home.jsp)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?typeid=5](http://localhost:8080/bodgeit/product.jsp?typeid=5)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=5](http://localhost:8080/bodgeit/product.jsp?prodid=5)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/register.jsp](http://localhost:8080/bodgeit/register.jsp)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=4](http://localhost:8080/bodgeit/product.jsp?prodid=4)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/login.jsp](http://localhost:8080/bodgeit/login.jsp)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=7](http://localhost:8080/bodgeit/product.jsp?prodid=7)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=6](http://localhost:8080/bodgeit/product.jsp?prodid=6)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.8888022663776384&comments&null](http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.8888022663776384&comments&null)
  
  
  * Method: `GET`
  
  
  * Evidence: `Apache-Coyote/1.1`
  
  
  
  
Instances: 62
  
### Solution
<p>Ensure that your web server, application server, load balancer, etc. is configured to suppress the "Server" header or provide generic details.</p>
  
### Reference
<p>http://httpd.apache.org/docs/current/mod/core.html#servertokens</p><p>http://msdn.microsoft.com/en-us/library/ff648552.aspx#ht_urlscan_007</p><p>http://blogs.msdn.com/b/varunm/archive/2013/04/23/remove-unwanted-http-response-headers.aspx</p><p>http://www.troyhunt.com/2012/02/shhh-dont-let-your-response-headers.html</p>
  
#### CWE Id : 200
  
#### WASC Id : 13

  
  
  
### Hash Disclosure - MD4 / MD5
##### Low (Low)
  
  
  
  
#### Description
<p>A hash was disclosed by the web server - MD4 / MD5</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/search.jsp](http://localhost:8080/bodgeit/search.jsp)
  
  
  * Method: `GET`
  
  
  * Attack: `D65BB524409CD35AC07846C2FD0375B6`
  
  
  * Evidence: `D65BB524409CD35AC07846C2FD0375B6`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `8040AADF10AE4ABA967F94B53A11899E`
  
  
  * Evidence: `8040AADF10AE4ABA967F94B53A11899E`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `4A3DE1AD0D4D5075CCE91D91F5A331D0`
  
  
  * Evidence: `4A3DE1AD0D4D5075CCE91D91F5A331D0`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit](http://localhost:8080/bodgeit)
  
  
  * Method: `GET`
  
  
  * Attack: `4E54163A850E9AC2FAB0CBB6C040510A`
  
  
  * Evidence: `4E54163A850E9AC2FAB0CBB6C040510A`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=8](http://localhost:8080/bodgeit/product.jsp?prodid=8)
  
  
  * Method: `GET`
  
  
  * Attack: `044BB085D07E10E83AB9A5582D875F5C`
  
  
  * Evidence: `044BB085D07E10E83AB9A5582D875F5C`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=21](http://localhost:8080/bodgeit/product.jsp?prodid=21)
  
  
  * Method: `GET`
  
  
  * Attack: `3DFFF692E3F6F8ED961346B7B79AADD0`
  
  
  * Evidence: `3DFFF692E3F6F8ED961346B7B79AADD0`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `DD054A4CD4B9C775984DB5062154FCEA`
  
  
  * Evidence: `DD054A4CD4B9C775984DB5062154FCEA`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=25](http://localhost:8080/bodgeit/product.jsp?prodid=25)
  
  
  * Method: `GET`
  
  
  * Attack: `FBED77936632019EE632B1C4CED86E1D`
  
  
  * Evidence: `FBED77936632019EE632B1C4CED86E1D`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=28](http://localhost:8080/bodgeit/product.jsp?prodid=28)
  
  
  * Method: `GET`
  
  
  * Attack: `3F30D703A42EA2643F8155AFC5297A3F`
  
  
  * Evidence: `3F30D703A42EA2643F8155AFC5297A3F`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=24](http://localhost:8080/bodgeit/product.jsp?prodid=24)
  
  
  * Method: `GET`
  
  
  * Attack: `F87B7F54D1CDA6D37719F7A944AF5127`
  
  
  * Evidence: `F87B7F54D1CDA6D37719F7A944AF5127`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `8EFF215E60BBF5FFEB07ED222CE098FE`
  
  
  * Evidence: `8EFF215E60BBF5FFEB07ED222CE098FE`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `CA4D787D74F61DAC4A109E1EA9F31373`
  
  
  * Evidence: `CA4D787D74F61DAC4A109E1EA9F31373`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=22](http://localhost:8080/bodgeit/product.jsp?prodid=22)
  
  
  * Method: `GET`
  
  
  * Attack: `DB5442839FCCFE328479340EE80FA661`
  
  
  * Evidence: `DB5442839FCCFE328479340EE80FA661`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=29](http://localhost:8080/bodgeit/product.jsp?prodid=29)
  
  
  * Method: `GET`
  
  
  * Attack: `486BC530B3BD4E3596CE0AF301DC738B`
  
  
  * Evidence: `486BC530B3BD4E3596CE0AF301DC738B`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/register.jsp](http://localhost:8080/bodgeit/register.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `8154D0C0065663F60EA90401975D4FEE`
  
  
  * Evidence: `8154D0C0065663F60EA90401975D4FEE`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `1C53273C7E20154D4BF6043951CA8599`
  
  
  * Evidence: `1C53273C7E20154D4BF6043951CA8599`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `21D1F60C7C76E6315078C82C3EA8F4A0`
  
  
  * Evidence: `21D1F60C7C76E6315078C82C3EA8F4A0`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=32](http://localhost:8080/bodgeit/product.jsp?prodid=32)
  
  
  * Method: `GET`
  
  
  * Attack: `5EBB8C65AA85C5F995AE1DDE71D66362`
  
  
  * Evidence: `5EBB8C65AA85C5F995AE1DDE71D66362`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `6DC303728EB4E1EB00E630AFC3CB60F8`
  
  
  * Evidence: `6DC303728EB4E1EB00E630AFC3CB60F8`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Attack: `09661CED281CF46405EF83E86879B430`
  
  
  * Evidence: `09661CED281CF46405EF83E86879B430`
  
  
  
  
Instances: 112
  
### Solution
<p>Ensure that hashes that are used to protect credentials or other resources are not leaked by the web server or database. There is typically no requirement for password hashes to be accessible to the web browser.      </p>
  
### Other information
<p>D65BB524409CD35AC07846C2FD0375B6</p>
  
### Reference
<p>https://www.owasp.org/index.php/Top_10_2013-A6-Sensitive_Data_Exposure</p><p>http://projects.webappsec.org/w/page/13246936/Information%20Leakage</p><p>http://openwall.info/wiki/john/sample-hashes</p>
  
#### CWE Id : 200
  
#### WASC Id : 13

  
  
  
### Storable and Cacheable Content
##### Informational (Medium)
  
  
  
  
#### Description
<p>The response contents are storable by caching components such as proxy servers, and may be retrieved directly from the cache, rather than from the origin server by the caching servers, in response to similar requests from other users.  If the response data is sensitive, personal or user-specific, this may result in sensitive information being leaked. In some cases, this may even result in a user gaining complete control of the session of another user, depending on the configuration of the caching components in use in their environment. This is primarily an issue where "shared" caching servers such as "proxy" caches are configured on the local network. This configuration is typically found in corporate or educational environments, for instance.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.6348328989514952&comments&null](http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.6348328989514952&comments&null)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=14](http://localhost:8080/bodgeit/product.jsp?prodid=14)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/style.css](http://localhost:8080/bodgeit/style.css)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=13](http://localhost:8080/bodgeit/product.jsp?prodid=13)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=11](http://localhost:8080/bodgeit/product.jsp?prodid=11)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/home.jsp](http://localhost:8080/bodgeit/home.jsp)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=12](http://localhost:8080/bodgeit/product.jsp?prodid=12)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.16928314968163027&comments&null](http://localhost:8080/bodgeit/contact.jsp?anticsrf=0.16928314968163027&comments&null)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=10](http://localhost:8080/bodgeit/product.jsp?prodid=10)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=21](http://localhost:8080/bodgeit/product.jsp?prodid=21)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=31](http://localhost:8080/bodgeit/product.jsp?prodid=31)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=18](http://localhost:8080/bodgeit/product.jsp?prodid=18)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=20](http://localhost:8080/bodgeit/product.jsp?prodid=20)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=30](http://localhost:8080/bodgeit/product.jsp?prodid=30)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=17](http://localhost:8080/bodgeit/product.jsp?prodid=17)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=16](http://localhost:8080/bodgeit/product.jsp?prodid=16)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=32](http://localhost:8080/bodgeit/product.jsp?prodid=32)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=15](http://localhost:8080/bodgeit/product.jsp?prodid=15)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/search.jsp?q=ZAP](http://localhost:8080/bodgeit/search.jsp?q=ZAP)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `GET`
  
  
  * Evidence: `In the absence of an explicitly specified caching lifetime directive in the response, a liberal lifetime heuristic of 1 year was assumed. This is permitted by rfc7234.`
  
  
  
  
Instances: 61
  
### Solution
<p>Validate that the response does not contain sensitive, personal or user-specific information.  If it does, consider the use of the following HTTP response headers, to limit, or prevent the content being stored and retrieved from the cache by another user:</p><p>Cache-Control: no-cache, no-store, must-revalidate, private</p><p>Pragma: no-cache</p><p>Expires: 0</p><p>This configuration directs both HTTP 1.0 and HTTP 1.1 compliant caching servers to not store the response, and to not retrieve the response (without validation) from the cache, in response to a similar request. </p>
  
### Reference
<p>https://tools.ietf.org/html/rfc7234</p><p>https://tools.ietf.org/html/rfc7231</p><p>http://www.w3.org/Protocols/rfc2616/rfc2616-sec13.html (obsoleted by rfc7234)</p>
  
#### CWE Id : 524
  
#### WASC Id : 13

  
  
  
### Non-Storable Content
##### Informational (Medium)
  
  
  
  
#### Description
<p>The response contents are not storable by caching components such as proxy servers. If the response does not contain sensitive, personal or user-specific information, it may benefit from being stored and cached, to improve performance.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit](http://localhost:8080/bodgeit)
  
  
  * Method: `GET`
  
  
  * Evidence: `302`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/advanced.jsp](http://localhost:8080/bodgeit/advanced.jsp)
  
  
  * Method: `POST`
  
  
  * Evidence: `500`
  
  
  
  
Instances: 2
  
### Solution
<p>The content may be marked as storable by ensuring that the following conditions are satisfied:</p><p>The request method must be understood by the cache and defined as being cacheable ("GET", "HEAD", and "POST" are currently defined as cacheable)</p><p>The response status code must be understood by the cache (one of the 1XX, 2XX, 3XX, 4XX, or 5XX response classes are generally understood)</p><p>The "no-store" cache directive must not appear in the request or response header fields</p><p>For caching by "shared" caches such as "proxy" caches, the "private" response directive must not appear in the response</p><p>For caching by "shared" caches such as "proxy" caches, the "Authorization" header field must not appear in the request, unless the response explicitly allows it (using one of the "must-revalidate", "public", or "s-maxage" Cache-Control response directives)</p><p>In addition to the conditions above, at least one of the following conditions must also be satisfied by the response:</p><p>It must contain an "Expires" header field</p><p>It must contain a "max-age" response directive</p><p>For "shared" caches such as "proxy" caches, it must contain a "s-maxage" response directive</p><p>It must contain a "Cache Control Extension" that allows it to be cached</p><p>It must have a status code that is defined as cacheable by default (200, 203, 204, 206, 300, 301, 404, 405, 410, 414, 501).   </p>
  
### Reference
<p>https://tools.ietf.org/html/rfc7234</p><p>https://tools.ietf.org/html/rfc7231</p><p>http://www.w3.org/Protocols/rfc2616/rfc2616-sec13.html (obsoleted by rfc7234)</p>

  
  
  
### User Controllable HTML Element Attribute (Potential XSS)
##### Informational (Low)
  
  
  
  
#### Description
<p>This check looks at user-supplied input in query string parameters and POST data to identify where certain HTML attribute values might be controlled. This provides hot-spot detection for XSS (cross-site scripting) that will require further review by a security analyst to determine exploitability.</p>
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=27](http://localhost:8080/bodgeit/product.jsp?prodid=27)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=12](http://localhost:8080/bodgeit/product.jsp?prodid=12)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=14](http://localhost:8080/bodgeit/product.jsp?prodid=14)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=32](http://localhost:8080/bodgeit/product.jsp?prodid=32)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=16](http://localhost:8080/bodgeit/product.jsp?prodid=16)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=30](http://localhost:8080/bodgeit/product.jsp?prodid=30)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=21](http://localhost:8080/bodgeit/product.jsp?prodid=21)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=30](http://localhost:8080/bodgeit/product.jsp?prodid=30)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/basket.jsp](http://localhost:8080/bodgeit/basket.jsp)
  
  
  * Method: `POST`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=29](http://localhost:8080/bodgeit/product.jsp?prodid=29)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=16](http://localhost:8080/bodgeit/product.jsp?prodid=16)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=17](http://localhost:8080/bodgeit/product.jsp?prodid=17)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=13](http://localhost:8080/bodgeit/product.jsp?prodid=13)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=23](http://localhost:8080/bodgeit/product.jsp?prodid=23)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=10](http://localhost:8080/bodgeit/product.jsp?prodid=10)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=10](http://localhost:8080/bodgeit/product.jsp?prodid=10)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=28](http://localhost:8080/bodgeit/product.jsp?prodid=28)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=25](http://localhost:8080/bodgeit/product.jsp?prodid=25)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=11](http://localhost:8080/bodgeit/product.jsp?prodid=11)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
  
* URL: [http://localhost:8080/bodgeit/product.jsp?prodid=25](http://localhost:8080/bodgeit/product.jsp?prodid=25)
  
  
  * Method: `GET`
  
  
  * Parameter: `content-type`
  
  
  
  
Instances: 31
  
### Solution
<p>Validate all input and sanitize output it before writing to any HTML attributes.</p>
  
### Other information
<p>User-controlled HTML attribute values were found. Try injecting special characters to see if XSS might be possible. The page at the following URL:</p><p></p><p>http://localhost:8080/bodgeit/product.jsp?prodid=27</p><p></p><p>appears to include user input in: </p><p></p><p>a(n) [input] tag [value] attribute </p><p></p><p>The user input found was:</p><p>prodid=27</p><p></p><p>The user-controlled value was:</p><p>27</p>
  
### Reference
<p>http://websecuritytool.codeplex.com/wikipage?title=Checks#user-controlled-html-attribute</p>
