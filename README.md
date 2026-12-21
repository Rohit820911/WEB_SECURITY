# Web security lab notes

I use PortSwigger Web Security Academy and OWASP Juice Shop to study how web applications handle user input, permissions and business rules. These are my notes from controlled labs.

## Start here

[Excessive trust in client-side controls](./PORT_SWIGGER/Excessive_Trust_in_Client-Side_Controls.md) explores a simple design question. Which parts of a purchase should the server calculate for itself?

## Browse by topic

### Business logic

- [Excessive Trust in Client-Side Controls](./PORT_SWIGGER/Excessive_Trust_in_Client-Side_Controls.md)
- [High-level logic vulnerability](./PORT_SWIGGER/High-level_logic_vulnerability.md)

### GraphQL

- [Accidental exposure of private GraphQL fields](./PORT_SWIGGER/Accidental_exposure_of_private_GraphQL_fields.md)
- [Finding a hidden GraphQL endpoint](./PORT_SWIGGER/Finding%20a_Hidden_GraphQL_Endpoint.md)
- [CSRF over GraphQL](./PORT_SWIGGER/Performing_CSRF_exploits_over_GraphQL.md)
- [Bypassing GraphQL Brute Force Protections](./PORT_SWIGGER/Bypassing_GraphQL_Brute_Force_Protections.md)

### Server-side template injection

- [Basic template injection](./PORT_SWIGGER/Basic_server-side_template_injection.md)
- [Basic template injection (code context)](./PORT_SWIGGER/Basic_server-side_template_injection%28code_context%29.md)
- [Using template documentation](./PORT_SWIGGER/Server-side_template_injection_using_documentation.md)
- [Unknown template language with a documented exploit](./PORT_SWIGGER/Server-side_template_injection_in_an_unknown_language_with_a_documented_exploit.md)
- [Template injection sandbox](./PORT_SWIGGER/Server-Side_Template_Injection_Sandbox.md)

### OS command injection

- [Blind OS command injection with time delays](./PORT_SWIGGER/Blind_OS_command_injection_with_time_delays.md)
- [Blind OS command injection with output redirection](./PORT_SWIGGER/file.md)

### DOM-based XSS · Juice Shop

- [DOM-based XSS](./JUICE_SHOP/DOM_XSS.txt)
