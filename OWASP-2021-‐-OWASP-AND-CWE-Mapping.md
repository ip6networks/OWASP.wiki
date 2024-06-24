[OWASP-CWE Mapping](https://cwe.mitre.org/data/definitions/1344.html)

1) **Broken access control** - 
- Authorization bypass through user controller key
- CORS Misconfiguration - Cross-Origin Resource Sharing ( wildcard or adding access to untrusted domains) -- Access--Control-Allow_origin: "null" Allows access to everyone(SUPER VULNERABLE) (shodan.io)
- CSRF - Cross-Site Request Forgery - check csrf - account takeover

2) **Cryptographic failures** - 
- Use strong encryption
- Use of hard corded crypto key
- Insufficient Entropy - Lack of quality of randomness , like using username in the password


3) **Injection** -
-User input validation - dont trust user input, validate all inputs, properly validated inputs can prevent over 90% of injection attacks. Make sure data is validated against defined schema, credit card and email are properly formatted, length and range and validate association (eg. correct postal code for correct country)
- Improper Neutralization of Special Elements used in a sql command('sql injection')

4) **Insecure Design** - 
- Secure SDLC - Planning , analysis , design, implementation, testing and integration and maintenance.
- OWASP Lifecycle instead- Planning, design, development, testing, release.
- Threat Modelling
- CWE- Unrestricted upload of a file with dangerous type

5) **Security Misconfiguration** - 
- Improper Hardening - error message, directory listing, access control are all easy targets
- exposure of sesitive information through environmental variables - 
- sesitive cookie in https session without 'secure' attribute
- password in config file

6) **Vulnerable and Outdated Components** - 
- No mapped cwe because 3rd party dependant
- Use of unmaintained 3rd party components
- Really important to discover what components are being used both server side and client side of the application so it can be maintained properly
- Mitigation - Audits and remove components not needed, conduct inventories in a continual basis, follow new cve and nvd
- OWASP Dependancy check tool - .net and java. experimental - python etc.
