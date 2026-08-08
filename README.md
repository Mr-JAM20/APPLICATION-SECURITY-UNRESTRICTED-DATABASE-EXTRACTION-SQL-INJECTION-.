# APPLICATION-SECURITY-UNRESTRICTED-DATABASE-EXTRACTION-SQL-INJECTION-.
Unrestricted database extraction via SQL injection (SQLi) is a critical security vulnerability where insecure application code allows external input to directly manipulate backend SQL queries. This flaws permits unauthorized actors to bypass logic gates, query database metadata, and dump entire tables or schemas without restriction. 
* Vulnerability Category: Injection (OWASP A03:2021)
* Target Environment: PortSwigger Web Security
* Core Tools Used: Burp Repeater
## Methodology & Execution
* Traced an unvalidated query parameter route inside a product classification menu item filter string
* Injected a boolean conditional string escape array ('+OR+1=1--) inside Burp Repeater to hijack the back-end application lookup statement syntax logic.
### ANALYSIS
* Bypassed the logical application search boundaries, prompting the target database schema structure to bypass hidden access controls and dump the complete catalog database contents.
#### REMEDIATION
* Remediation: Enforce structured Parameterized Queries (Prepared Statements) across all backend runtime architectures
