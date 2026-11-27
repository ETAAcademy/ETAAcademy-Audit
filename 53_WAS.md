# ETAAcademy-Audit: 53. Web Application Security

<table>
  <tr>
    <th>title</th>
    <th>tags</th>
  </tr>
  <tr>
    <td>53 WAS</td>
    <td>
      <table>
        <tr>
          <th>audit</th>
          <th>basic</th>
          <th>article</th>
          <td>WAS</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

[Github](https://github.com/ETAAcademy)｜[Twitter](https://twitter.com/ETAAcademy)｜[ETA-Audit](https://github.com/ETAAcademy/ETAAcademy-Audit)

Authors: [Evta](https://twitter.com/pwhattie), looking forward to your joining

# Trust Boundaries Under Attack: A Practical Guide to Web Application Security

Serious web vulnerabilities often look unrelated on the surface. SQL injection changes a database query, cross-site request forgery abuses a browser session, server-side request forgery turns an application into a network proxy, and a checkout flaw allows a required payment step to be skipped. Beneath those differences, however, the same architectural failure appears again and again: data, identity, authority, or application state crosses a trust boundary without the system enforcing what that input is allowed to mean.

That observation offers a more durable way to understand web security than memorizing payloads. The important questions are where an application interprets untrusted data, where it borrows the identity or privileges of another component, and where it assumes that a user has followed the intended sequence of actions. Once those boundaries are visible, seemingly different bugs can be analyzed with the same method, and remediation can target the design error rather than one known attack string.

This applies that model to nine major classes of web vulnerability: SQL injection, OS command injection, directory traversal, cross-site request forgery (CSRF), server-side request forgery (SSRF), cross-origin resource sharing (CORS) misconfiguration, authentication weaknesses, broken access control, and business logic flaws.

Where category names are useful, this follows the OWASP Top 10 taxonomy: Broken Access Control is A01, Insecure Design is A04, Security Misconfiguration is A05, Identification and Authentication Failures is A07, and SSRF is A10. These labels help organize risk, but the trust-boundary model exposes relationships that a category list alone can hide.

## A Unified Model of Trust Boundaries

A request does not travel through a web application as inert text. The browser decides which cookies to attach. A reverse proxy and web framework parse the request. Application code interprets fields, determines identity, and chooses an operation. A database or shell may assign executable structure to a string. A filesystem resolves separators, parent references, and symbolic links. An outbound client gives the application access to other network locations. Finally, business code decides whether the current state permits a sensitive transition. Each stage has its own syntax, authority, and assumptions.

A vulnerability arises when input receives more authority than the design intended. One recurring failure is the mixing of instructions and data. A customer name is supposed to be a database value, but string concatenation lets it alter SQL syntax. A directory name is supposed to be an argument, but a shell parses it as operators and additional commands. The same mistake appears at different interpreters: text that should have occupied a fixed data position is allowed to modify the structure of the operation itself.

A second failure occurs when a trusted component acts for an untrusted party. A browser automatically sends an authenticated session cookie with a cross-site request, so a malicious page may be able to induce an action under the victim's identity. A server-side fetcher may reach loopback interfaces, private services, or metadata endpoints that an external requester cannot contact directly. In both cases, the attacker is not necessarily gaining the trusted component's credentials. Instead, the attacker is steering a component that already has useful authority.

A third pattern is deriving identity or permission from client-controlled state. An object identifier says which record the requester wants, not whether the requester owns it. A role field, account cookie, or multi-factor authentication flag supplied by the client cannot be the authoritative source for a security decision. The server must derive the principal from a validated session and evaluate that principal against the current object, tenant, action, and context.

The fourth pattern is checking an invariant once and then assuming that it remains true. A price may change after it is displayed, a discount may no longer be justified when checkout begins, and a payment or approval step may not actually have completed. A secure workflow treats those conditions as current server-side facts and revalidates them at the protected action. The existence of an earlier page view, client field, or stale status flag is not proof that a prerequisite still holds.

These four patterns also define the assessment method developed later: map controlled data, identity, and state; identify the interpreter or authority at each boundary; state the required invariant positively; and verify it at the protected operation. The objective is not merely to find one successful payload, but to determine whether the property holds across every route and representation that reaches the same security-sensitive function.

Trust boundaries rarely align neatly with one HTTP request. A value received on one route may be stored and interpreted later by a background worker, reporting job, or administrative tool. A database value can become a second-order input when another component embeds it in a query, command, path, or URL. Review must therefore follow values across persistence and service boundaries and confirm that validation and use share the same canonical representation. The later assessment section expands this method with complementary behavioral testing, code-level tracing, and risk-controlled evidence.

## Interpreter and Resource Boundaries

SQL injection, OS command injection, and directory traversal affect different subsystems, yet they share a basic design error. The application gives untrusted text structural meaning inside a privileged operation. A database interprets delimiters and operators, a shell interprets control syntax and substitutions, and a filesystem interprets absolute paths, separators, parent components, and symbolic links. Secure design narrows or removes that interpretation: bind database values structurally, call native APIs instead of a shell, and resolve filesystem objects beneath a server-selected root.

### SQL Injection: Keeping Values Out of Query Structure

SQL injection occurs when user-controlled input changes the structure of a statement sent to a relational database. A typical vulnerable implementation assembles a query by concatenating a request parameter between quotation marks. The programmer intends the parameter to occupy one value position, but the database receives only a completed string. If the parameter contains a quote, comment marker, Boolean operator, or appended clause, the parser may treat those characters as part of the statement rather than as literal data.

An authentication query illustrates the distinction. Suppose a query is meant to select a user only when both a username and password match. If the username is concatenated into the statement, an input that closes the string literal and begins a database comment can remove the password condition from the effective query. The exact comment syntax depends on the database; for example, MySQL generally requires whitespace or a control character after two hyphens. That platform detail matters during analysis, but it does not change the root cause. The application failed to preserve the boundary between query grammar and a supplied value.

The potential impact depends on both the vulnerable statement and the privileges of the database account. Injection may disclose confidential rows, change or delete records, bypass authentication, or invoke database features that communicate with the network or operating system. It does not automatically grant every capability the database platform supports. The reachable operation, enabled features, account permissions, outbound connectivity, and surrounding application behavior determine the real consequence. This is why least privilege and database hardening remain important even after the unsafe query construction is corrected.

SQL injection is often classified by the channel through which information becomes observable. In-band injection returns useful evidence through the application's ordinary response. Database error messages may expose syntax or schema details, while a union-based technique may append compatible rows to the result the page already renders. Blind or inferential injection does not return the target value directly. Instead, a tester asks questions whose answers change page content or response time. Out-of-band injection makes a database feature communicate through another channel, commonly DNS or HTTP, when the platform, permissions, and egress policy allow it.

A Boolean test demonstrates why a small response difference can be consequential. If adding an always-true condition preserves the normal page while an always-false condition predictably removes content, the application may be exposing a one-bit oracle. The trivial comparison can then be replaced with a condition about a stored value, such as whether a character at a particular position equals a candidate. Repetition can reconstruct a string even though the application never prints it. A linear search is easy to understand but request-intensive; comparisons over character codes can reduce the number of questions through binary search. Any authorized test of this kind needs conservative rates and an explicit stopping condition because repeated queries may create substantial application and database load.

Timing provides another oracle when response content is invariant. PostgreSQL, MySQL, and Microsoft SQL Server expose different delay mechanisms, so a test must match the actual database. More importantly, a single slow response proves little. Network jitter, connection pools, background load, and naturally slow code paths can imitate a delay. Reliable analysis compares several samples with a normal baseline and looks for a repeatable difference tied to the tested condition.

Out-of-band behavior is similarly conditional. Some database platforms expose procedures or functions capable of causing name resolution or network access. A unique callback observed at an authorized listener can confirm that a value reached such a feature even when the application returned a generic response. The technique works only if the relevant feature exists, the database account can use it, and the environment permits the outbound communication. A missing callback is therefore not proof that the query is safe; egress controls may have interrupted the signal. Conversely, defenders should remove unnecessary network-capable database features and restrict outbound access so that a query flaw cannot easily become a data-exfiltration channel.

Black-box discovery begins by identifying inputs that may influence database operations. Query parameters and form fields are obvious candidates, but JSON properties, cookies, selected headers, stored profile values, and values received asynchronously can also reach a later query. A controlled assessment compares ordinary behavior with carefully chosen delimiters, paired true and false conditions, repeated delay probes, and unique out-of-band identifiers where the rules of engagement permit them. Raw error output is useful evidence, but the absence of errors means only that errors may be suppressed; it does not establish structural binding.

Source review should trace untrusted values into database APIs rather than assume that a familiar function name is safe or unsafe by itself. Raw string concatenation is a strong signal, but wrappers, object-relational mappers, stored procedures, and query builders can hide dynamic construction. Stored procedures are safe only when their inputs remain parameters and their internal implementation does not assemble unsafe dynamic SQL. An ORM can also expose raw-query escape hatches. Logs from the application and database help establish whether a probe was rejected by validation or reached the parser.

Union-based analysis adds structural requirements. The appended query must return the same number of columns as the original result, and corresponding positions must have compatible types. In a controlled lab, the column count can be inferred by changing an ordering position until it exceeds the result width or by increasing the number of null placeholders until the union is accepted. Null is useful because it is broadly compatible with SQL types; individual positions can then be checked for their ability to carry text. Real applications complicate this process by suppressing errors, hiding output positions, or using unknown table and column names. Those variations show why a memorized string is less useful than understanding the database parser and the application's rendering behavior.

The primary defense is structural parameterization. The statement is parsed with a fixed placeholder, and the supplied value is transmitted separately with an explicit type. A malicious-looking value remains data because it never becomes part of the statement grammar.

<details><summary>The contrast in Java is small but decisive:</summary>

```java
// Vulnerable: request data becomes SQL syntax.
String sql = "SELECT balance FROM user_data WHERE username = '"
           + request.getParameter("customerName") + "'";
ResultSet rows = conn.createStatement().executeQuery(sql);

// Secure: the statement is fixed before the value is bound.
String secureSql = "SELECT balance FROM user_data WHERE username = ?";
PreparedStatement query = conn.prepareStatement(secureSql);
query.setString(1, request.getParameter("customerName"));
ResultSet secureRows = query.executeQuery();
```

</details>

Prepared statements should be used for every data value. Some structural choices, such as a sort column or direction, cannot be bound as ordinary values. Those choices should be mapped from a small set of client options to exact server-selected identifiers, not copied into the statement after escaping. Escaping alone is a fragile primary defense because it varies by database, character set, and syntactic context. The safe question is not whether known dangerous characters were removed, but whether untrusted text ever participates in building query structure.

Abstractions do not eliminate this obligation. Stored procedures are safe only when their parameters remain bound values and their implementation does not rebuild unsafe dynamic SQL. Object-relational mappers normally parameterize routine comparisons, but raw-query escape hatches, interpolated fragments, and dynamically selected identifiers can restore the original flaw. Source review should trace those exceptional paths as carefully as direct statement APIs. Input validation still has value for enforcing business rules, yet it should supplement structural binding rather than serve as a substitute for it.

Defense in depth limits the consequence of a mistake that survives code review. The application database account should have only the permissions its functions require. Dangerous procedures and operating-system integrations should be disabled when unnecessary. Database hosts should have tightly controlled egress, raw errors should not be exposed to clients, dependencies and database software should be patched, and anomalous queries or repeated rejections should be observable. These measures do not replace parameterization, but they reduce the reach of a single vulnerable statement and make exploitation more likely to be detected.

### OS Command Injection: Removing the Shell Boundary

OS command injection is the operating-system counterpart to SQL injection. It occurs when application code constructs a command string from user-controlled values and sends that string to a shell. The input may have been intended as a hostname, filename, directory, or utility option, yet a shell assigns special meaning to chaining operators, pipes, redirections, newlines, variable expansion, backticks, and command substitution. Once that interpreter is involved, a supposed argument may become a second command or alter the control flow of the first.

Two conditions define the central risk: the application invokes a shell, and an untrusted value can influence the resulting command without a strict structural boundary. Some vulnerable wrappers make both the executable and its argument request-controlled; others fix the utility but concatenate one parameter. The latter is still dangerous because an attacker may terminate or extend the argument using syntax recognized by the target shell. The injected process runs with the service account's privileges rather than automatically becoming an administrator, but that identity may still read application secrets, modify writable content, contact internal services, or reach a separate privilege-escalation path.

Shell semantics differ across POSIX shells, Windows Command Prompt, and PowerShell. On common shells, conditional AND and OR operators decide whether a second command runs according to the first command's exit status. A semicolon separates sequential POSIX commands regardless of the first result, while an ampersand may alter execution or separation behavior. Backticks and dollar-parenthesis syntax perform command substitution in many Unix-like shells. Even familiar diagnostic utilities differ by platform: a count flag accepted by Unix-like `ping` is not the flag normally used by Windows. These variations make metacharacter stripping and generic payload assumptions unreliable.

Testing begins with features that plausibly launch local programs: diagnostic tools, media and document converters, archive handlers, backup jobs, version-control wrappers, and administrative scripts. An in-band flaw may place standard output or error text directly into the HTTP response. Blind execution provides no such output, so an authorized tester may compare repeated delays, create a harmless marker in a test-only location, or use a unique DNS or HTTP callback under the assessment's control. Timing evidence requires several measurements against a baseline, just as it does for blind SQL injection. A callback confirms some outbound behavior, but failure to observe one may simply mean that egress is blocked.

Code review should search for process-execution sinks such as `exec`, `system`, `popen`, `shell_exec`, `proc_open`, runtime execution methods, and subprocess functions. The function name is only a starting point. Reviewers must determine whether shell interpretation is enabled, whether the executable is fixed by server code, whether arguments are passed as a structured array or joined into one string, and whether untrusted input can introduce options as well as additional commands. A library call can be unsafe when explicitly configured to use a shell, while a subprocess call with a fixed executable and a real argument vector may avoid shell grammar entirely.

The strongest defense is architectural: do not launch an external command when a language or operating-system library can perform the operation. File creation, directory management, DNS resolution, compression, image handling, and many administrative tasks have structured APIs.

<details><summary>Replacing a command string with a direct API removes the interpreter rather than trying to escape every syntax it understands:</summary>

```python
# Vulnerable: a shell parses the combined string.
import os
os.system("mkdir /var/user_dirs/" + dir_name)

# Secure: a filesystem API receives a constrained path component.
from pathlib import Path
if not (dir_name.isascii() and dir_name.isalnum()):
    raise ValueError("Invalid directory name")
(Path("/var/user_dirs") / dir_name).mkdir(parents=False, exist_ok=False)
```

</details>

The secure version both removes the shell and limits the name to the narrow form the feature requires. Validation remains necessary because a native API prevents shell injection but does not automatically enforce every business or filesystem rule. If an external process is genuinely required, server code should select a fixed executable, pass a structured argument array with shell interpretation disabled, and validate each argument according to its actual type. The process should run under a low-privilege identity with resource and time limits, restricted file access, and no unnecessary network egress. Escaping can support a carefully reviewed integration, but it should not be the primary security boundary because quoting rules are contextual and platform-specific.

Argument arrays also require semantic review. A string can cease to be shell syntax yet still become a dangerous option understood by the selected program, particularly when a value begins with a hyphen or names an output location. The calling code should constrain hostnames, paths, counts, formats, and flags according to the feature's narrow business purpose and use an end-of-options marker when the program supports one. Removing the shell closes an important interpreter boundary; it does not grant arbitrary arguments a safe meaning inside every utility.

### Directory Traversal: Proving Filesystem Containment

Directory traversal, or path traversal, occurs when an application accepts a filename or path and resolves it without proving that the final filesystem object remains inside an approved directory. On POSIX systems, a parent component moves resolution up one level, and excess parent components remain at the filesystem root. On Windows, both forward and backslashes may act as separators. Absolute paths, encoded separators, repeated decoding, case rules, Unicode normalization, and symbolic links add further interpretations that simple string filters often miss.

Consider an image endpoint that is intended to open a file beneath a fixed image directory. If it merely concatenates the directory with a supplied filename, repeated parent components can escape the intended root and reach another readable file. The application account's operating-system permissions still apply. A conventional demonstration may reach the POSIX account list, which is commonly readable but does not contain modern password hashes; those normally reside in a restricted shadow file. In a real application, source code, configuration files, private keys, logs, or cloud credentials may be more consequential targets.

The operation used after resolution determines the impact. A read API may disclose a file, while a template inclusion function may interpret the selected content as program code. If an attacker can combine traversal with an upload, a writable log, or another controllable local file, inclusion can escalate from disclosure to code execution. This distinction is important when rating a finding: path traversal establishes an escape from the intended namespace, but the accessible files, permissions, and behavior of the sink determine what the escape permits.

Candidate inputs include fields named for files, paths, templates, documents, images, exports, archives, or downloads, but semantics matter more than names. A path may also be stored in a database, derived from an archive member, or passed through several services before it is opened. Black-box testing should prefer synthetic files and controlled locations, then compare returned content, error shapes, and response behavior across relevant encodings and separators. File-operation tracing in a test environment can reveal the exact path presented to the operating system after proxies and frameworks have decoded it.

White-box review follows untrusted data into file openers, stream constructors, template includes, archive extractors, upload destinations, and download handlers. The crucial question is whether validation and use operate on the same canonical filesystem object. A check on the raw URL is insufficient if a framework decodes it again. A check on a normalized string can still be insufficient if a later filesystem lookup follows a symbolic link outside the root. Reopening a name after validating it can introduce a time-of-check/time-of-use race if an attacker can change a directory or link between those operations.

Several intuitive defenses fail because they recognize a spelling rather than enforce containment. Removing one occurrence of a parent sequence can expose a new parent sequence from nested input. Blocking only forward slashes ignores platforms that accept backslashes. Checking before all decoding steps misses encoded or double-encoded components. Requiring an apparently safe prefix does not help if traversal follows that prefix, and checking a filename extension says nothing about which canonical file will be opened. Embedded null bytes affected some older C-based boundaries, although modern PHP, Python, Java, and Node.js runtimes generally reject them in filesystem paths. The lasting lesson is not to add every historical bypass to a deny-list; it is to validate the final object using the same semantics as the file operation.

The safest interface does not accept a path at all. A client supplies an opaque identifier, and server code maps it to one of the files the feature is allowed to expose. When the valid set is finite, an exact filename allow-list provides the same positive policy. If dynamic file selection is unavoidable, the application should resolve the supplied component against a fixed base directory, canonicalize both base and candidate, and require the candidate to remain beneath the base before access.

Normalization collapses textual path components, while real-path resolution applies the filesystem's view and follows symbolic links. Java's `Path.startsWith` compares path components, so a sibling such as `/var/www/images-backup` does not satisfy this check; converting the paths to strings would lose that guarantee. The example captures containment for an existing target at check time, but it remains vulnerable to a check-to-use race if an attacker can replace path components before the file is opened. Where the platform supports them, handle-based APIs can open a path relative to a trusted pre-opened directory and reject symlink traversal, allowing the application to use the validated handle instead of reopening the name.

Archive extraction and file creation deserve the same containment model even though the destination may not exist when validation begins. An archive member name or upload name is still untrusted path input, and a link placed inside an allowed directory can redirect a later open outside it. Production code should use APIs designed for relative, handle-based access where possible, reject unsupported link types, and keep creation and use within the protected directory context. Canonical string comparison is foundational, but the file handle—not a previously checked spelling—is the strongest object on which to continue the operation.

Least privilege completes the boundary. The service identity should be unable to read unrelated secrets or write executable locations. Upload, template, and static-content directories should have permissions appropriate to their distinct purposes. Rejected escapes and unusual target paths should be logged without recording sensitive content. Tests should cover the separators, encodings, symbolic-link behavior, and case semantics of the actual deployment rather than assuming that development and production filesystems resolve paths identically.

### The Common Engineering Lesson

These three vulnerability classes are best prevented by defining what untrusted input is allowed to select, then using an interface that preserves that restriction. A prepared statement lets a value fill a database slot without changing SQL grammar. A native library call performs one operation without asking a shell to parse a command language. An opaque file identifier or canonical containment check limits selection to an approved filesystem namespace. In each case, positive structure is stronger than deleting suspicious characters.

The same principle also improves assessment quality. A single blocked quote does not prove that all queries are parameterized, a rejected semicolon does not prove that no other shell representation is accepted, and a stripped parent sequence does not prove that a file remains under its root. Reviewers should test the security property across every relevant path and verify the server-side implementation at the point of use. Application privileges, egress policy, filesystem permissions, logging, and isolation then provide additional layers that limit impact if the primary boundary fails.

## Delegated Authority: When a Trusted Component Acts for Untrusted Input

Having examined interpreters, the next boundary is delegated authority: an untrusted party steers a component that already holds useful privileges. In SSRF, the server contributes its network reach and service identity; in CSRF, the browser contributes the user's ambient credentials; and in a CORS failure, the server instructs the browser to expose a response across an origin boundary that should have remained closed.

These vulnerabilities are often confused because all three involve one system acting on behalf of another. Their security properties are nevertheless distinct. SSRF is primarily about where a server may connect and what authority accompanies that connection. CSRF is about whether a browser-authenticated state change reflects the user's intent. CORS is about which browser origins may read a cross-origin response. A sound design must ask all three questions separately: may this component send the request, may the requested action occur, and may the requesting context read the result?

### SSRF: Borrowing the Server's Network Position

Server-side request forgery appears when an application retrieves a network resource selected wholly or partly by an untrusted user without strictly constraining the destination. Features that fetch remote content are common and often legitimate: stock checks, webhook validators, image importers, document previews, feed readers, link unfurlers, proxy endpoints, and integrations with internal microservices all need to make outbound requests. The risk begins when the client receives more control over the destination than the feature requires.

Suppose a stock-check endpoint accepts a URL for an upstream inventory service. The visible feature may be narrow, but an unrestricted URL turns it into a general-purpose request primitive. A caller may try to substitute a loopback address, a private service, a link-local metadata endpoint, or a host under the caller's control. The application then becomes a confused deputy: the external requester chooses where to go, while the server supplies the ability to get there.

The server is usually more powerful than the requester in ways that are not obvious at the HTTP boundary. Internal administration services may trust local or private-network callers. A cloud workload may be able to contact a metadata service and obtain instance information or temporary credentials. Internal APIs may accept the application's workload identity automatically. Firewalls and routing rules may expose services to the application tier that are unreachable from the public Internet. The downstream system sees the application server as the source of the connection, not the external user who selected its destination.

That distinction makes SSRF impact architecture-dependent. The same coding error may have limited consequences in an isolated worker with tightly filtered egress, yet become severe on a host that can reach administration planes, databases, metadata services, or overprivileged internal APIs. Metadata hardening, including mechanisms intended to make simple credential retrieval harder, is useful defense in depth, but it does not replace destination validation, network isolation, or least-privilege workload identities.

The combination of SSRF and excessive downstream privilege was illustrated by the Capital One breach: SSRF provided a route to cloud credentials, while excessive IAM permissions enabled broad access to S3 data. In AWS environments, IMDSv2 can make simple metadata theft harder, but metadata protection cannot replace strict URL policy, filtered egress, and narrowly scoped instance or workload roles.

An outbound request should be authorized over canonical URL components rather than approved because its raw text looks familiar. If parsing a candidate URL produces a scheme, hostname, and effective port, a compact positive policy is:

$$
\Pi(u)=\langle s,h,p\rangle, \qquad \Phi_{\mathrm{component}}(u)=(s\in\mathcal{S}_{\mathrm{approved}})\land(h\in\mathcal{H}_{\mathrm{approved}})\land(p\in\mathcal{P}_{\mathrm{approved}})
$$

For a narrow integration, the approved scheme may contain only HTTPS, the hostname set may contain a few exact business destinations, and the permitted port may be only 443. This component rule is necessary, not sufficient: the fetcher must also reject ambiguous forms and user information, enforce any path policy, authorize every resolved address, bind an approved address to the connection, and repeat the complete decision after each redirect. The decision must fail closed, while network policy supplies a second barrier if application validation fails.

#### In-Band and Blind Behavior

SSRF is commonly described as in-band or blind according to what the application reveals after the forged request. In an in-band SSRF, the application returns some or all of the upstream result. Internal HTML, API responses, metadata documents, or error messages may become directly visible. In blind SSRF, the server makes the connection but suppresses the body. A generic status, an authorized external callback, or a timing difference may be the only observation.

Blind does not mean harmless. A request with no reflected response can still invoke an administrative operation, reach an internal service with a separate vulnerability, or disclose connectivity through DNS or HTTP interaction. It simply removes the easiest response channel.

Timing provides, at best, a weak oracle. A responsive service, an immediate connection reset, and a silently dropped packet may produce different delays, but queues, DNS caches, retries, connection pools, rate limits, and ordinary network variability can produce similar patterns. A responsible assessment compares repeated samples with a baseline and avoids broad internal scanning unless the agreed scope explicitly permits it. Likewise, the absence of an external callback does not prove that a feature is safe: public egress may be blocked while private destinations remain reachable.

Authorized discovery begins with features that accept or derive network locations. Obvious parameter names such as `url`, `target`, `host`, `endpoint`, `callback`, `webhook`, or `image` are useful leads, but the data path matters more than the label. A hostname may be assembled from several fields, retrieved from stored configuration, or passed through a queue to a background worker. With source access, review must follow untrusted values into HTTP clients, URL openers, socket functions, DNS lookups, document processors, webhook dispatchers, and headless browsers. It must then continue through parsing, validation, resolution, redirect handling, connection creation, and response processing.

A behavioral review first establishes the legitimate request and its expected upstream destination. A unique hostname under the tester's control can then show whether the application performs DNS resolution or an HTTP request without requiring contact with a real internal service. DNS and HTTP observations should be considered separately: resolution may occur even when a later connection is blocked. An interaction proves that some back-end component used the supplied value, but it does not by itself identify that component, show which protocols are reachable, or establish access to sensitive data. Headers consumed by analytics, logging, or proxy infrastructure can also trigger server-side lookups, so the evidence must be traced to the responsible path before impact is claimed.

Response behavior also needs interpretation. Status changes, error shapes, and latency may reveal that the destination passed through different layers, while an unchanged response may conceal an asynchronous fetch. Redirects, alternate schemes, encoded hosts, user-information fields, IPv6 forms, and multiple DNS answers deserve review because each can change the final network destination. Any controlled internal check should use a benign test-only resource and occur only when the rules of engagement permit it. Once unauthorized reachability is established, increasingly harmful requests add risk without improving the conclusion.

#### Why URL Filters Are Easy to Bypass

Most weak SSRF defenses compare strings instead of authorizing the destination the network client will actually use. Blocking the literal text `127.0.0.1`, for example, does not block every representation a parser or socket library might understand as loopback. Depending on the platform, an address may be accepted as a single integer, a shortened form, octal or hexadecimal notation, or an IPv4-mapped IPv6 value. Support varies across libraries, which is exactly why enumerating suspicious spellings is not a stable policy. The application should parse and resolve the host, then classify every resulting IPv4 and IPv6 address.

Parser disagreement creates another gap. A validation library and a fetching library may interpret user information, backslashes, fragments, whitespace, percent encoding, Unicode, or port delimiters differently. In a URL shaped like `http://expected.example@127.0.0.1/`, the familiar name is user information, while the destination host is loopback. A substring check may approve the text even though a standards-aware client connects somewhere else. The safer pattern is to parse once with a well-tested URL implementation, reject ambiguous or unsupported forms, validate the structured result, and avoid handing the original untrusted string to another component that will reinterpret it.

DNS introduces time and multiplicity into the decision. A hostname can resolve to several A and AAAA records, so checking only one address leaves the others unexamined. DNS rebinding exploits a more direct check-to-use gap: a validator resolves an attacker-controlled name to a public address and approves it, while the HTTP client later resolves the same name to a private or loopback address. Resolver caches, operating-system behavior, proxies, and DNS time-to-live values affect whether a particular attempt works, but the design flaw is consistent. The address approved by policy must be safely bound to the actual connection, and every resolution result must satisfy the policy. For HTTPS, that binding must preserve hostname verification rather than weakening TLS merely to pin an address.

Redirects are a separate destination change. A fetcher may approve an external URL, receive a redirect, and then follow it to an internal service. Disabling redirects is the safest default. When a legitimate use case requires them, each hop needs an independent check of scheme, hostname, effective port, resolved addresses, and destination class, together with a strict hop limit. Sensitive headers and credentials must not be forwarded across host boundaries. Approval of the first URL cannot be inherited by a different final destination.

The most robust design avoids accepting arbitrary URLs in the first place. A client can submit an opaque resource identifier, while the server maps that identifier to a fixed, server-owned destination. Where flexible destinations are essential, the fetch path should use a small positive allow-list, normally permit only required schemes, reject user information and unexpected ports, inspect every resolved address, and block loopback, private, link-local, multicast, unspecified, reserved, and metadata ranges as additional layers. Path constraints may also be appropriate when an integration needs only a narrow part of an approved service.

The request itself needs limits. Short connection, read, and total timeouts prevent a destination from occupying a worker indefinitely. Response-size limits reduce memory and bandwidth exposure. The application should return only expected structured fields rather than reflecting arbitrary upstream headers, status values, or bodies. It should not forward client cookies, authorization data, or internal headers to a selected destination. Logging should record policy decisions, redirects, resolution results, and final destinations without copying secrets embedded in URLs.

Protocol support should be equally narrow. A feature designed to retrieve HTTPS content has no reason to accept local-file, raw-socket, or other unrelated schemes. Content processing must not quietly broaden the boundary either: image converters, document renderers, and headless browsers may perform secondary fetches after the initial URL has been approved. The destination policy and network isolation need to cover those subordinate requests as well as the application's first connection.

Application validation is only one layer. Fetch-capable workers should live in a network segment with no route to administration interfaces, databases, orchestration APIs, or metadata services unless a documented requirement says otherwise. Public egress can be restricted to known business destinations through an egress proxy, service mesh, cloud security policy, or equivalent control. IPv4 and IPv6 require equivalent treatment. A dedicated low-privilege workload identity limits what an internal API will accept even if the network path is available. These controls bound the consequences of the parsing bug or configuration mistake that eventually escapes application review.

The central SSRF lesson is therefore not “block internal IP strings.” It is to retain server authority over destinations, make one canonical policy decision, connect to the destination that was actually approved, and constrain the fetcher's network reach so a failed check does not expose the entire internal environment.

### Browser Trust Starts with the Origin Boundary

The browser presents a different kind of deputy. It stores credentials, selects cookies for matching destinations, and enforces a boundary between documents that come from different origins. Understanding that boundary is necessary before separating CSRF from CORS.

An origin consists of a URL's scheme, host, and port. Paths, query strings, and fragments do not participate. Two URLs are same-origin only when all three components match:

$$
\Omega(U)=\langle\mathrm{scheme}(U),\mathrm{host}(U),\mathrm{effectivePort}(U)\rangle, \qquad U_1\approx_{\mathrm{SOP}}U_2\iff\Omega(U_1)=\Omega(U_2)
$$

Thus, two paths on `https://app.example` share an origin, while HTTP and HTTPS versions differ by scheme and effective port. A subdomain differs by host, and an explicit non-default port creates another origin.

The same-origin policy, or SOP, primarily restricts what browser scripts can read across origins. It does not stop every cross-origin request from being sent. Links navigate, images load, and HTML forms submit across origins as ordinary web behavior. This send-versus-read asymmetry explains the different roles of CSRF and CORS. CSRF abuses the browser's ability to send an authenticated request whose response the attacker often cannot read. A CORS misconfiguration tells the browser that an untrusted origin may read a response it would otherwise withhold.

Cookie `SameSite` policy uses the related but different concept of a _site_, not the strict scheme-host-port origin tuple. Cross-origin and cross-site are therefore not interchangeable. Cookie selection, request credentials mode, third-party-cookie restrictions, HTTP authentication, and client-certificate behavior can all affect whether authority accompanies a request. Neither a CSRF analysis nor a CORS analysis is complete without considering those browser policies.

### CSRF: Ambient Credentials Without Proof of Intent

Cross-site request forgery exploits a routine browser feature: when the browser sends a request to a destination, it may attach credentials automatically. A session cookie lets a stateless HTTP application recognize a previously authenticated user, but it also creates ambient authority. The browser supplies authentication context because of where the request is going, not because the user explicitly approved every operation.

If a third-party page can construct all values required by a sensitive endpoint, the browser may send the request with the victim's session cookie. The server then sees a syntactically valid request and a genuine session, yet has no independent evidence that the victim intended the action. CSRF is consequently not a failure of password strength or session-token randomness. It is a failure to distinguish authenticated transport from authorized intent.

Three questions provide a useful triage. First, does the endpoint perform a meaningful state change, such as replacing an email address or password, transferring value, changing a role, creating an API key, or altering administrative configuration? Second, does the browser supply the authority automatically, usually through a cookie? Third, can the attacker predict every required request value because no correctly implemented, victim-specific token or other independent proof is required? The conjunction matters. A missing token on a harmless read is not the same as a forged high-impact mutation, while an apparently minor state change may still become important in an application-specific chain.

The usual impact is integrity rather than disclosure. SOP may hide the response from the attacker's page, but it does not undo the requested state transition. An email replacement can support account recovery, a payment instruction can move value, and an administrative action can have system-wide consequences. Availability can also be affected through deletion, lockout, or destructive configuration. Risk should be evaluated from the server-side result, not from whether the initiating page sees a success message.

Although cookies are the most common ambient credential, the broader mechanism includes HTTP authentication and client certificates. Conversely, an API that requires trusted application code to place a bearer token explicitly in an authorization header is not exposed to the same basic image or form technique. Its token storage and CORS policy still need review, but a hostile page cannot use an ordinary HTML form to invent the required header.

#### Method and Content-Type Gaps

State-changing operations should not be implemented through `GET`. Browsers and intermediaries treat it as a safe method, and cross-origin pages can trigger it through navigation or resource loading. Moving an operation to `POST` is necessary but not sufficient because HTML forms can also submit cross-origin requests using browser-supported form encodings.

<details><summary>The following minimal form illustrates the browser primitive with a synthetic test value:</summary>

```html
<form method="POST" action="https://bank.example/email/change">
  <input type="hidden" name="email" value="test-account+changed@example.test" />
  <button type="submit">Submit test request</button>
</form>
```

</details>

The page cannot set the target's session cookie; the browser selects it according to destination and cookie policy. Nor does the form grant access to the response. It simply demonstrates why a cookie and a `POST` method do not prove that the request came from the target application's own interface.

A common bypass appears when a defensive filter protects a verb rather than the underlying action. Middleware may validate a CSRF token on `POST`, while a controller accepts the same parameters through `GET`, a method override, an alternate content type, or another route. Moving the payload to that representation reaches the same mutation without the check. The durable fix is to constrain each route to intended methods and encodings, then apply the protection to every representation that can reach the state-changing domain operation.

Testing should begin by mapping authenticated operations that create, update, approve, delete, send, purchase, enroll, or change permissions. The reviewer determines the authentication mechanism, accepted methods and content types, token behavior, cookie attributes, and actual server-side result. Removing a token, substituting a token from another test session, changing the method, or reproducing a request from a controlled cross-site document can reveal gaps, but a response status alone is not proof. The authoritative state must be checked with dedicated accounts and non-destructive values. With source access, review includes framework middleware, exclusions, annotations, API configuration, reverse-proxy behavior, and the point at which validation occurs relative to the mutation.

Framework support is valuable only while it remains enabled on every relevant path. Route exemptions added for third-party callbacks, legacy handlers, or an API migration can unintentionally include browser-facing operations. A controller may also invoke the protected domain action through a second route that never passes through the expected filter. Review therefore starts with the framework's normal protection model, identifies every departure from it, and confirms the effective behavior through the deployed stack. Gateways and reverse proxies may rewrite methods or paths in ways that are not obvious from a controller alone.

Token validation must occur at the endpoint that performs the mutation, not merely on the page that displays a link or form. Otherwise a direct request can skip the presentation layer while reaching the same business function. The same principle applies to every unsafe method—`POST`, `PUT`, `PATCH`, and `DELETE`—and to alternate encodings of the operation. Security attaches to the state change, not to one convenient route shape.

#### Proving Intent with Layered Controls

For traditional session-backed applications, a synchronizer token is the clearest application-layer control. The server generates a cryptographically random value, associates it with the authenticated session, makes it available to the legitimate form or trusted script context, and validates it immediately before every protected mutation. A missing, malformed, expired, or mismatched value is rejected before state changes. A token from one account must not work in another account's session.

The token must remain independent of ambient credentials. Sending it only as another cookie does not prove intent because the browser will attach that cookie to a forged request too. Tokens should have sufficient entropy, an appropriate lifetime, and secure generation. They should not appear in URLs, where browser history, access logs, analytics, and referrer data may disclose them. JavaScript clients often return a token in a custom header that ordinary cross-site forms cannot set, but the server must validate the value and keep CORS narrow; the header's name alone is not a security property.

The double-submit pattern compares a cookie value with a separately submitted value and can support stateless designs. A naive implementation is unsafe when an attacker can plant a chosen cookie through a related subdomain, header-injection weakness, or cookie-tossing behavior. A safer variant uses an HMAC-signed token bound to a session-specific value, validates it in constant time, and uses appropriately scoped or host-prefixed cookies. A signature over an otherwise portable attacker-chosen token is not enough. The essential property is proof that the requester knows a value the attacker could neither choose nor transplant into the victim's context.

`SameSite` cookies add a browser-enforced layer. `Strict` withholds a cookie in cross-site contexts and gives the strongest restriction, though it can disrupt legitimate inbound navigation. `Lax` generally withholds the cookie from common cross-site `POST` and background-request patterns while allowing it on some top-level navigations using safe methods. `None` permits cross-site use and, in modern browsers, normally requires `Secure`. An omitted attribute often receives a Lax-like default, but exact behavior can depend on browser defaults, schemeful-site rules, cookie age, redirects, and compatibility handling.

These caveats explain why SameSite should reinforce rather than replace server validation. `Lax` still allows credentials on some top-level safe-method navigations, so a sensitive `GET` action remains dangerous. Applications may also require legitimate cross-site cookie use. A session-bound token continues to prove application context even when business requirements make the cookie policy less restrictive.

Cookie attributes solve different parts of the problem. `Secure` prevents the session cookie from being sent over an unencrypted connection, while `HttpOnly` keeps ordinary page scripts from reading it; neither establishes intent for a state change. SameSite limits when the browser attaches it across sites, but it cannot correct a controller that mutates state through a supposedly safe navigation. Treating the attributes, token check, route method, and optional origin evidence as separate layers makes failures easier to reason about than relying on any one browser default.

Exact `Origin` or `Referer` checking can provide another signal. A substring search is unsafe because an attacker can place the expected domain text inside a URL they control. Referrer information may also be absent or reduced by privacy policy. If header validation is used, the application should parse the value and compare the complete scheme, host, and effective port with an explicit allowed origin. It needs a deliberate fail-safe policy for missing headers rather than silently accepting every omission. Header checks are valuable defense in depth, while synchronizer tokens remain the more direct control for browser form workflows.

Sensitive operations may additionally require recent password confirmation, step-up authentication, transaction signing, or an explicit confirmation. Those measures address more than CSRF: they also reduce the consequences of a stolen or unattended authenticated session. The core invariant remains that a valid session identifies the user, while a separate control establishes intent for the protected action.

### CORS: Granting Cross-Origin Read Access Safely

Cross-origin resource sharing is a server-declared policy that relaxes SOP for selected browser origins. When a script makes a cross-origin request, the browser supplies an `Origin` header. The server may respond with `Access-Control-Allow-Origin` to identify an origin that may read the response. If credentialed cross-origin access is required, `Access-Control-Allow-Credentials: true` participates in that decision.

CORS does not authenticate the caller, authorize the underlying business operation, or stop a non-browser client from sending a request. It controls whether browser JavaScript may see the response. A CORS vulnerability occurs when the server names an origin that should not have that read access, especially when the response contains data available through the victim's authenticated session.

Credentials require careful wording. `Access-Control-Allow-Credentials` does not itself make a browser send cookies. The script's credentials mode, cookie SameSite settings, third-party-cookie restrictions, HTTP authentication state, and client-certificate behavior still apply. A vulnerable policy becomes exploitable only when the browser actually sends relevant authority, the endpoint returns data the victim may access, and the response authorizes the requesting origin.

The wildcard has an important limitation: a browser will not expose a credentialed response when `Access-Control-Allow-Origin` is `*`. Applications with several trusted front ends therefore often generate a specific ACAO value dynamically. That can be secure, but only if the inbound origin is first matched exactly against a closed trusted set. Blindly reflecting whatever the client supplied recreates wildcard reach while allowing an explicit origin to be combined with credentials.

#### How Origin Validation Fails

The `Origin` header is untrusted input. The most direct flaw reads it and returns it unchanged with credential support. Any web origin can then nominate itself as trusted. Less obvious implementations search for a familiar string. A suffix check for `bank.example` may accept a separately registered name such as `evilbank.example`; a prefix check may accept `bank.example.attacker.example`. An unanchored or incorrectly escaped regular expression creates similar ambiguity. The correct question is not whether an origin contains an approved-looking fragment, but whether its normalized scheme, host, and effective port exactly match a deliberately trusted origin.

Scheme is part of that identity. An HTTPS service should not casually trust an HTTP counterpart. If an unencrypted origin is authorized, a party able to alter local-network traffic may inject script there and inherit its cross-origin read access. Non-default ports are likewise separate origins. Tenant subdomains require an explicit ownership model rather than a loose suffix expression, and every trusted subdomain must remain controlled; an abandoned DNS target can turn an old allow-list entry into attacker-controlled authority.

The serialized origin `null` also deserves explicit treatment. Sandboxed iframes without same-origin permission, `data:` documents, local files, and other opaque contexts can emit `Origin: null`. No organization owns that string, and an attacker can create an opaque origin. A sensitive service should not trust it unless a narrowly justified design requires it and its consequences have been analyzed. Allowing `null` with credentials can expose responses to a sandboxed document, subject to normal browser cookie policy.

Public pages and local services introduce a different case. Credentials are not necessary for every CORS impact. A developer tool or internal daemon on loopback may expose sensitive unauthenticated data because its designers assume that `127.0.0.1` is private. JavaScript from a public site can still send a request from the user's browser. If the local service returns a permissive CORS policy, the remote page may read the result and bridge a network boundary. `Access-Control-Allow-Origin: *` is suitable only for resources deliberately public to every web origin, not for internal data that merely happens to lack cookies.

Preflight is not an authorization boundary. Browsers send an `OPTIONS` request before some non-simple cross-origin requests, but simple requests do not require one, and non-browser clients can call the endpoint directly. Passing or failing preflight controls browser access to the cross-origin exchange; it does not replace authentication, authorization, input validation, or CSRF protection on the actual operation. The application must apply its security policy when the real request arrives.

Browser JavaScript also cannot freely choose its own `Origin` header; the browser derives the value from the document context. An interception proxy is useful for asking how the server responds to hypothetical origins, but a policy probe is not yet a browser exploit. The tested origin must correspond to a context an untrusted party can actually create, the browser must send any required credentials under its cookie policy, and the response must contain information that matters. This distinction prevents a permissive-looking header from being overstated when the practical preconditions are absent, while also preventing a genuinely readable authenticated response from being dismissed as a mere configuration issue.

An authorized CORS review examines both public and authenticated routes because middleware and route groups may differ. A proxy can set arbitrary Origin values to probe reflection, exact matching, sibling domains, scheme and port variants, regular-expression errors, and `null`. Final exploitability, however, must be confirmed in a real browser context that can emit the tested origin and with representative cookie settings. Raw response headers show policy behavior; they do not by themselves prove that credentials are sent or that JavaScript can read sensitive content. Dedicated accounts and synthetic data keep that confirmation controlled.

With source access, the reviewer locates centralized middleware, route-level overrides, framework annotations, origin callback functions, and regular expressions. The review covers missing origins, opaque origins, case and port normalization, credentials, allowed methods, allowed headers, and policy differences between actual and preflight responses. It also verifies that the protected endpoint still performs ordinary authentication and object-level authorization independently of CORS.

#### Exact Matching and Least Privilege

<details><summary>A small set of complete origins is easier to audit than a pattern. The following Express example binds origins, methods, headers, and credential use to one route. It also distinguishes a real CORS preflight from an unrelated `OPTIONS` request.</summary>

```javascript
const POLICIES = new Map([
  [
    "/api/account",
    {
      origins: new Set([
        "https://webapp.company.example",
        "https://admin.company.example",
      ]),
      methods: new Set(["GET"]),
      headers: new Set(["content-type"]),
      credentials: true,
    },
  ],
]);

const isPreflight = (req) =>
  req.method === "OPTIONS" &&
  Boolean(req.headers.origin) &&
  Boolean(req.headers["access-control-request-method"]);

app.use((req, res, next) => {
  const origin = req.headers.origin;
  const policy = POLICIES.get(req.path);
  const preflight = isPreflight(req);
  if (policy) res.vary("Origin");
  if (preflight) {
    res.vary("Access-Control-Request-Method");
    res.vary("Access-Control-Request-Headers");
  }

  if (!origin || !policy || !policy.origins.has(origin)) {
    return preflight ? res.sendStatus(403) : next();
  }

  const requestedMethod = preflight
    ? req.headers["access-control-request-method"]
    : req.method;
  if (!policy.methods.has(requestedMethod)) {
    return preflight ? res.sendStatus(403) : next();
  }

  res.setHeader("Access-Control-Allow-Origin", origin);
  if (policy.credentials) {
    res.setHeader("Access-Control-Allow-Credentials", "true");
  }
  if (!preflight) return next();

  const headers = (req.headers["access-control-request-headers"] || "")
    .toLowerCase()
    .split(",")
    .map((value) => value.trim());
  if (headers.some((name) => name && !policy.headers.has(name))) {
    return res.sendStatus(403);
  }

  res.setHeader("Access-Control-Allow-Methods", [...policy.methods].join(", "));
  res.setHeader("Access-Control-Allow-Headers", [...policy.headers].join(", "));
  return res.sendStatus(204);
});
```

</details>

Exact matching is the beginning of a safe policy, not its entirety. If cross-origin browser access is unnecessary, the service should omit CORS headers. If it is required, only the specific HTTPS origins, methods, request headers, and endpoints needed by the integration should be exposed. Credential support should be enabled only where authenticated cross-origin reads are genuinely required. `null` should remain outside sensitive allow-lists. Internal and loopback services should not be readable by arbitrary web origins, and approved subdomains should be monitored for loss of ownership.

Policy must be consistent on actual and preflight responses and across route-level overrides. Allowing a method or request header in preflight does not authorize the operation, but inconsistencies make the intended browser contract difficult to audit. The trusted set should remain centralized and small, while each endpoint exposes no more capability than its integration needs. When an origin is removed from operational control, its CORS trust should be removed at the same time rather than left as an inert-looking configuration entry.

The underlying response must still obey normal authorization. CORS does not create the victim's permission; it can expose data the victim was already allowed to retrieve across an unintended boundary. Conversely, omitting ACAO prevents an untrusted browser script from reading the response but does not necessarily stop the request or its side effects. That is why a correct CORS configuration cannot substitute for CSRF defenses on state-changing routes.

### CSRF and CORS Protect Different Halves of the Browser Boundary

The cleanest comparison is to separate sending from reading. CSRF asks whether another site can cause an authenticated browser to perform a meaningful action without independent proof of the user's intent. The attacker often needs no access to the response. CORS asks whether JavaScript from another origin is allowed to read a response that SOP would normally hide. The server may process a valid, authorized read for the victim and still make a policy error by exposing its result to the wrong origin.

A hardened application therefore does not choose between CSRF and CORS controls. It keeps state-changing `GET` routes out of the design, validates session-bound anti-CSRF tokens across every accepted mutation path, uses an appropriate SameSite policy, and applies exact origin checks as an additional layer. Separately, it emits CORS headers only for complete trusted origins and only on the endpoints that need cross-origin browser access. Authentication and object-level authorization remain mandatory regardless of either browser policy.

This unified view clarifies where each control belongs. The browser may lend ambient credentials, while the server may lend network reach and workload identity; in either case, the deputy has more power than the party directing it. Network allow-lists and egress policy constrain the server's outbound authority, CSRF tokens and state-safe routing establish intent before browser-authenticated mutations, and exact CORS allow-lists preserve the cross-origin read boundary. Authentication and object-level authorization remain necessary underneath all three. The controls are not interchangeable, but each binds borrowed authority to an exact context and keeps the enforcement point authoritative rather than client-controlled.

## Authentication Must Establish Authoritative Identity

Securing interpreters and delegated authority still does not establish who may act or whether current state permits an action. An application can parameterize its database queries, avoid shell command construction, constrain outbound requests, and still give an attacker another user's account or complete an unpaid transaction. The common failure is misplaced trust: the server accepts identity, privilege, or business state from a source that can describe what should happen but cannot prove that it is allowed to happen.

Authentication, authorization, and business logic are closely connected, but they answer different questions. Authentication establishes who is interacting with the application. Session management carries that established identity across otherwise stateless requests. Authorization decides whether that identity may perform a particular action on a particular resource in the current context. Business logic determines whether the requested operation is valid for the domain: whether prerequisites have been met, values lie inside their permitted ranges, and the proposed state transition preserves the application's invariants.

A request can satisfy one layer while violating the next. A genuine session cookie proves only that a session exists; it does not prove ownership of the object named in the URL. An administrator-shaped request does not prove that its sender is an administrator. A payment reference submitted by a browser does not prove that the payment succeeded. The durable rule is that security-relevant facts must be derived from authenticated, integrity-protected, server-authoritative state and rechecked at the operation that uses them.

### Authentication Is a Lifecycle

Authentication is not confined to a login form. It begins with enrollment and credential creation, continues through password verification and any additional factors, and extends into recovery, session issuance, password changes, factor replacement, and logout. A strong primary login can be undermined by a recovery endpoint that accepts a predictable token, an MFA enrollment route that lacks recent-authentication checks, or a support process that can replace a factor without equivalent assurance.

This lifecycle view changes how an application should be reviewed. The question is not merely whether the password endpoint rejects an incorrect password. Reviewers must ask which routes can establish, restore, extend, or strengthen an identity; which evidence each route accepts; how that evidence is bound to an account and purpose; how long it remains valid; and whether it is consumed after use. Invitations, reset links, device-trust features, mobile APIs, and administrative support paths all participate in the same security boundary.

Transport protection is foundational throughout that lifecycle. Credentials, one-time codes, recovery tokens, and session identifiers must not be placed in URLs, where browser history, logs, analytics, and referrer behavior may expose them. TLS should protect every relevant page and endpoint, not only the request that contains the password. Session cookies require appropriate Secure, HttpOnly, and SameSite attributes, while the application still needs its own controls for authorization and request integrity.

Password policy also needs to address the threats that matter. Long, unique passwords and compatibility with password managers are more valuable than arbitrary composition rituals that encourage predictable variations. Compromised-password screening can reject values already known to attackers. Rate controls and abuse detection constrain online guessing, while MFA can limit the value of a stolen password when its enrollment, recovery, and session binding are sound. Phishing-resistant authenticators such as FIDO2/WebAuthn security keys and passkeys offer stronger protection against real-time credential relays than ordinary one-time codes, although their surrounding enrollment and recovery paths remain part of the design.

### Password Storage Is a Verification Invariant

Password storage must be designed for the moment after a database breach. The application should not store plaintext passwords or values that it can decrypt in bulk. It should store a verifier produced by a dedicated, adaptive password-hashing function using a unique random salt and tunable cost. Argon2id is a strong default where available; appropriately configured scrypt, bcrypt, or PBKDF2 may be suitable according to the platform and policy. Fast general-purpose hashes such as raw MD5, SHA-1, or SHA-256 remain inappropriate even when a salt is added, because an attacker can test guesses too quickly.

Let $P$ be the password, $s_u$ the unique salt for user $u$, $\kappa$ the work parameters, and $\mathcal{H}_{\mathrm{KDF}}$ a maintained password-hashing function. The storage and verification invariant is:

$$
H_u = \mathcal{H}_{\mathrm{KDF}}(P, s_u, \kappa),
\qquad
\mathrm{Verify}(P_{\mathrm{input}}, H_u) \in \{\mathrm{accept},\mathrm{reject}\}
$$

In production, the password-hashing library should generate the salt, encode the algorithm and cost parameters with the verifier, and perform verification through its supported API. Application code should not invent a concatenation scheme or implement its own comparison logic. Parameters should be reviewed as hardware and operational constraints change, and stored verifiers can be upgraded when users successfully authenticate.

Salting prevents identical passwords from producing one reusable value and defeats simple precomputed lookup across the entire database. The adaptive cost makes every offline guess more expensive. Neither property turns a weak or reused password into a strong secret, which is why storage, password selection, compromised-password screening, throttling, and additional factors must reinforce one another rather than being treated as interchangeable controls.

### Authentication Oracles and Abuse Controls

An authentication endpoint can disclose whether an account exists without ever saying “user found.” Different status codes, redirects, response bodies, lengths, hidden fields, and computation times can all become enumeration signals. A login route may return one generic sentence for every failure yet still reveal valid usernames because an existing account triggers an expensive password verification while a nonexistent account returns immediately.

The usual defensive pattern is to make the externally visible failure behavior comparable and to execute a comparable password-verification path for unknown accounts. A valid, precomputed dummy verifier using the same algorithm and cost as real accounts can support that design. A placeholder that the hashing library rejects immediately is not equivalent and may recreate the timing difference. The goal is not to promise that an entire network exchange is mathematically constant time; network scheduling, caches, and application load make that claim unrealistic. The goal is to remove stable, attacker-useful differences and confirm the result with repeated measurements.

Uniform behavior must extend beyond the primary login. Registration, password reset, username recovery, invitation acceptance, MFA, factor recovery, password change, and support endpoints may reveal the same fact. If the reset page says that an email was sent only for known accounts, it defeats a carefully normalized login response. A coherent disclosure policy therefore applies across every identity entry point.

Rate limiting belongs in trusted server-side storage. A cookie such as failed-attempts=3 is not a control because the client can delete or change it. Effective designs combine dimensions: a source-level limit can slow one origin, an account-level limit can protect a named identity, and broader risk signals can identify distributed attempts. Progressive delay, challenges, notification, and secure recovery may be safer than a simple permanent account lock, which an attacker could use to deny service to a victim.

Counters need an expiry model, concurrency safety, and consistency across application instances. Client addresses must be derived with awareness of trusted proxies rather than accepting an arbitrary forwarded header. Successful authentication should not blindly erase every signal that might be relevant to an ongoing distributed campaign. The exact thresholds are operational choices, but the invariant is not: the requester must not control the evidence used to decide whether further attempts are allowed.

### MFA Must Be Bound to the Pending Identity

Multi-stage authentication introduces an intermediate state. After the first stage, the server knows which account has presented a valid primary credential but has not yet completed authentication. The second-stage code or assertion must be verified for that same pending account, within the same authentication transaction, for the intended purpose, before a final session is issued.

A classic failure validates an attacker's own one-time code but selects the final account from a client-controlled cookie or request field. Each local check appears to succeed: the code is valid, the named account exists, and the session constructor works. The vulnerability lies in the missing relationship between those facts. A factor is meaningful only when it is bound to the identity and attempt it is meant to complete.

<details><summary>The server-side pattern is:</summary>

```python
@app.post("/login/mfa")
def complete_mfa():
    checkpoint = server_session.get("pending_auth")
    if not checkpoint or checkpoint["expires_at"] <= now():
        server_session.clear()
        return error("Authentication expired", 401)

    challenge_key = f"mfa-challenge:{checkpoint['challenge_id']}"
    account_key = f"mfa-account:{checkpoint['user_id']}"
    account_allowed = rate_limits.check_and_increment(
        account_key, max_attempts=20, window_seconds=3600
    )
    challenge_allowed = rate_limits.check_and_increment(
        challenge_key, max_attempts=5, window_seconds=300
    )
    if not account_allowed or not challenge_allowed:
        server_session.clear()
        return error("Too many verification attempts", 429)

    user = users.get(checkpoint["user_id"])
    code = request.form.get("code")
    if not user or not code or not mfa.verify_once(
        user, code, checkpoint["challenge_id"]
    ):
        return error("Invalid verification code", 401)

    rate_limits.reset(challenge_key)
    rate_limits.reset(account_key)
    server_session.clear()
    server_session["authenticated_user_id"] = user.id
    rotate_session_identifier()
    return redirect("/account")
```

</details>

The account identifier comes only from the server-held checkpoint. The submitted request carries the factor response, not the authority to choose which identity receives the resulting session. The example assumes that each shared rate-limit operation is atomic and that `verify_once` atomically consumes the challenge so concurrent requests cannot replay it. The account-wide counter survives creation of a fresh challenge; production abuse controls should also protect challenge issuance and incorporate trusted-source or device risk signals. A real implementation must rotate the pending session, handle a removed or disabled account, and protect factor enrollment and recovery with comparable assurance.

Recovery deserves particular attention because it is intentionally designed to operate when a normal factor is unavailable. A recovery token should be high entropy, purpose-bound, account-bound, short-lived, stored safely, and consumed once. Completing recovery should invalidate or review related sessions and notify the account holder through an appropriate channel. Factor replacement and password reset are security-sensitive operations in their own right, not administrative conveniences outside the authentication model.

## Authorization Must Evaluate the Whole Request

Authentication establishes a subject. Authorization decides whether that subject may carry out an action on an object in a context. Omitting any part of that decision creates familiar failure classes. Horizontal access-control failures let peers cross ownership or tenant boundaries. Vertical failures let a lower-privilege identity invoke an administrative capability. Context-dependent failures permit an action in an invalid resource or process state.

Under a default-deny policy, the decision can be summarized as:

$$
\mathrm{Allow}(u,a,o,c)
\iff
\mathrm{Authenticated}(u)
\land
\mathrm{PolicyPermits}(u,a,o,c);
\qquad
\mathrm{Deny}\ \text{otherwise}
$$

Here $u$ is the authenticated subject, $a$ the action, $o$ the object, and $c$ the relevant context, including tenant, ownership, delegation, resource state, and other application-specific conditions. A valid session supplies $u$; it does not make the remainder of the predicate true.

Broken access control is especially dangerous because the resulting requests often look ordinary. They use real routes, valid identifiers, and authentic sessions. Random identifiers may make an object harder to guess, but they do not grant or deny permission. If a user obtains another identifier through a log, link, browser history, analytics system, or unrelated disclosure, only a server-side ownership or policy check preserves the boundary.

### Horizontal, Vertical, and Contextual Boundaries

A horizontal rule distinguishes principals with similar roles. Two customers may both be allowed to view orders, but each should normally view only their own. A multi-tenant service must often enforce an even stronger partition: the subject and resource must belong to the same tenant before ownership or role is considered. Queries scoped by authenticated user or tenant can make this boundary structural, reducing the chance that a controller loads a peer's object and forgets to reject it.

A vertical rule distinguishes capabilities. Hiding an administrative link or blocking a route in client-side JavaScript improves the interface but does not enforce security. An HTTP client can call the endpoint directly. Administrative operations need server-side authorization based on an authenticated, integrity-protected identity and authoritative role or permission data. Role values submitted in a form, hidden input, unsigned cookie, or editable token claim cannot establish privilege.

Contextual authorization asks whether an otherwise permitted action is valid now. A customer may own an order but no longer be allowed to cancel it after shipment. An approver may have the correct role but be prohibited from approving their own request. A user may be allowed to change a password but required to reauthenticate before doing so. These are authorization decisions because permission depends on the relationship between the subject, action, resource, and current state.

Centralized enforcement helps ensure that every route passes through broad authentication, tenant, and role checks. It should be default-deny so a newly introduced route is not public until a policy grants access. Centralization does not eliminate the need for object-aware decisions inside domain services. A gateway can know that the caller has the customer role, but the service loading order 4821 is better positioned to enforce ownership and lifecycle constraints.

### Object-Scoped Authorization

<details><summary>An insecure direct object reference appears when the application accepts an object identifier and verifies only that the object exists. The secure pattern obtains the subject from the authenticated context, scopes the lookup or evaluates policy against the loaded resource, and rechecks state before mutation:</summary>

```python
@require_authenticated_user
def cancel_order(order_id):
    actor = current_user()

    with database.transaction() as tx:
        # Ownership is part of a row-locked lookup.
        order = tx.orders.find_for_update(
            id=order_id,
            tenant_id=actor.tenant_id,
            user_id=actor.id,
        )
        if order is None:
            return {"error": "Order not found"}, 404

        if order.status in {"SHIPPED", "DELIVERED"}:
            return {"error": "Order can no longer be cancelled"}, 409

        order.cancel()
        tx.audit.record("order.cancel", actor.id, order.id)
    return {"status": "cancelled"}, 200
```

</details>

The route does not accept user or tenant identity from the request. The row-locked query includes both boundaries, and the transaction validates state, applies the mutation, and writes the audit record against one authoritative version. Some applications deliberately return 404 rather than 403 when a cross-owner object exists so that the response does not disclose its presence. That choice does not alter the underlying requirement: the state change must be rejected.

Administrative delegation should be explicit rather than expressed as a broad bypass scattered through controllers. A policy service can decide whether a particular administrator may perform the same action across an ownership boundary, perhaps constrained by tenant, support assignment, or reason. The code that mutates the object should receive or obtain that decision through a consistent enforcement mechanism and record high-risk actions for audit.

Race conditions matter even when the visible check is correct. If an application checks ownership or order status, releases the transaction, and then mutates an object that can change concurrently, the decision may no longer describe the state being modified. A row lock is one option; a conditional update or optimistic version check can enforce the same invariant when it verifies that exactly one eligible row changed. Authorization should be evaluated against the authoritative version that will actually be committed.

### Testing Authorization Requires Multiple Identities

Authorization testing is relational, so a single account is insufficient. An authorized assessment should use at least two same-role test accounts to evaluate horizontal separation, representative accounts for relevant privilege levels, and an unauthenticated context. Multi-tenant applications also need test resources in separate tenants, while stateful operations need objects in representative lifecycle states.

Begin by mapping what each identity can legitimately see and do. Record the routes, methods, object identifiers, content types, and resulting state while exercising normal features. Then replay equivalent requests across identities, replace identifiers with those belonging to another dedicated test account, invoke administrative-shaped operations from a lower privilege, change methods and alternate representations, and call terminal actions without relying on the interface's navigation.

Response status and length are useful triage signals, not proof. A 200 response can contain a denial page, and a 403 response can arrive after an unintended mutation has already occurred. A response of similar length can carry different data, while a different length can conceal the same sensitive record. The tester must compare semantics and inspect the authoritative resource state. For a delete or cancellation test, the decisive evidence is whether the object changed, not whether the endpoint printed “success.”

Dedicated test records keep the assessment from reading or modifying real users' information. When demonstrating a cross-account failure, use accounts and objects created for that purpose and stop after establishing the agreed impact. Enumeration across production identifiers or destructive changes to unrelated data are unnecessary when one controlled differential proves the missing policy decision.

White-box review complements behavioral replay. Trace how identity is established, where tenant and role attributes originate, which routes invoke shared middleware, how data queries are scoped, and whether domain services repeat object-level checks. Search for direct lookups by client-supplied identifiers, ad hoc role comparisons, route exclusions, alternate HTTP methods, and background jobs that perform mutations outside the normal request policy.

The review should also examine credentials used by the application itself. A narrow application-level rule can be bypassed or magnified if the service connects to its database with unrestricted rights or runs under an operating-system identity with unnecessary access. Least privilege does not repair a missing ownership check, but it limits what an exploit chain can reach after another boundary fails.

## Business Logic Is Security Policy

Authorization decides whether an actor may attempt an operation; business logic must still decide whether that operation is valid for the domain. A business-logic vulnerability arises when an application permits a syntactically valid request that violates those rules. The attacker may use only documented fields and ordinary endpoints. The flaw is semantic: the server checks the wrong condition, trusts stale or client-controlled state, or assumes users will follow the interface in the intended order.

These failures do not reduce to a universal payload. A negative number may reverse a transfer in one ledger and be rejected harmlessly in another. Omitting a field may select an administrative branch in one application and apply a default in another. Replaying a request may duplicate a payment, resend an invitation, or do nothing depending on idempotency design. Review therefore begins with explicit statements of what must always be true.

High-value operations should have documented input domains, prerequisites, allowed state changes, authorization relationships, and postconditions. Those statements turn vague assumptions into testable contracts. If “shipping requires successful payment” is a security property, the shipping operation must verify authoritative payment state immediately before it commits. A prior visit to a payment page, a hidden form field, or a client-reported status is not evidence.

### Never Infer Privilege from Request Shape

One recurring error is treating the shape of a request as proof of who sent it. Suppose an administrator's password-reset form omits the current-password field while a user's self-service form includes it. A shared backend that interprets a missing field as “administrator request” lets any ordinary client select the privileged branch by deleting that parameter.

The correct decision starts with the authenticated subject. If the subject holds an authorized administrative capability, the server may follow a controlled reset path and audit the action. If the subject is changing their own password, the operation may require the current password or recent step-up authentication. If neither condition holds, the request is denied. Fields describe the requested operation; they do not confer the role required to perform it.

The same principle applies to prices, discounts, approval flags, ownership identifiers, and workflow markers. A browser can modify hidden fields and JSON properties, omit values the interface always sends, repeat fields, and invoke endpoints without loading their preceding pages. Values that influence a security decision must either be recomputed from authoritative data or be protected by a server-verifiable mechanism whose scope and lifetime match the operation.

### Authoritative State, Not Page Order

Multi-step features should be modeled as permitted server-side state changes rather than as a sequence of screens. The interface may guide an ordinary user through cart review, payment, and delivery, but an HTTP client can call reachable endpoints in any order. The delivery handler must therefore ask whether this order is in an appropriate paid state, not whether the requester appears to have arrived from the payment page.

Retries, cancellations, alternative payment paths, and recovery make real state models more complex than one linear sequence. Security does not require rejecting every path except a single “happy path.” It requires defining the allowed transitions, their prerequisites, and the identities permitted to perform them. Every terminal or irreversible action must validate those facts using current server-side data.

Intermediate state needs integrity and isolation. If phase one of an operation establishes a pending account, order, amount, or approval request, later phases should refer to the same server-held transaction. Allowing the client to replace the account identifier or amount between stages breaks the binding even when each stage validates its local inputs. Expiry and one-time consumption are important where stale or repeated transitions would be dangerous.

Concurrent requests expose another dimension. Two individually valid operations can violate an invariant when they race—for example, spending the same balance twice or consuming the same one-time approval. Checks and mutations must occur inside a transaction or other concurrency mechanism capable of preserving the invariant. An application that reads, decides, and writes without detecting intervening changes may be vulnerable even though its sequential tests pass.

### Numeric Domains Need Every Bound

Numeric validation must express the complete business domain, not one convenient threshold. A transfer rule that auto-approves every amount less than or equal to a fraud threshold accidentally includes zero and negative values. If the ledger subtracts the signed amount from one balance and adds it to another, a negative value can reverse the intended direction.

For amount $x$ and positive review threshold $\tau$, the valid decision domain is:

$$
\mathrm{Decision}(x)=
\begin{cases}
\mathrm{reject}, & x \le 0,\\
\mathrm{approve}, & 0 < x \le \tau,\\
\mathrm{review}, & x > \tau.
\end{cases}
$$

The complete rule may also constrain type, precision, currency, direction, account relationship, available balance, and transaction limits. Monetary values should use decimal arithmetic or integer minor units rather than binary floating point. Those checks should be evaluated together within the transaction that applies the balance changes so that concurrent activity cannot invalidate the decision before commit.

Boundary testing follows directly from the domain definition. Test zero, negative values, the smallest accepted positive unit, values immediately below and above the threshold, excessive precision, extreme magnitudes, and conflicting currency or direction fields. The objective is not indiscriminate fuzzing; it is to challenge every boundary and assumption encoded in the rule.

### Derived State Must Be Recomputed

Discount eligibility, authorization, quotas, risk decisions, inventory, and shipping eligibility are often derived from mutable facts. Storing the result as an enduring Boolean can create stale authority. A cart might earn a discount because it contains a qualifying item, retain a discount flag after that item is removed, and then check out at an unintended price.

At the point of use, the server should recompute the result from the current authoritative inputs or maintain a rigorously invalidated derived representation. The first approach is easier to reason about when computation is inexpensive. The same idea extends beyond pricing: an operation should not rely on an old “is owner,” “is approved,” or “has capacity” flag when the facts behind it may have changed.

Recomputation must not mean accepting the client's copy of the current state. Prices, product categories, roles, account status, and approval results should come from trusted server-side sources. A client may name an item and quantity, but the server determines the applicable unit price and whether the item qualifies for a promotion. Final totals and permissions are outputs of policy, not suggestions supplied by the browser.

### A Server-Authoritative State Example

<details><summary>The following example illustrates three properties without pretending to be a complete commerce platform: quantities have a positive domain, totals are recomputed from current server-held items, and payment and dispatch enforce current state.</summary>

```python
from decimal import Decimal, ROUND_HALF_EVEN

class Order:
    def __init__(self, order_id, owner_id):
        self.id = order_id
        self.owner_id = owner_id
        self.state = "CART"
        self.items = {}  # item_id -> positive integer quantity

    def add_item(self, item_id, quantity):
        if (self.state != "CART" or type(quantity) is not int
                or quantity <= 0):
            raise DomainError("Invalid cart change")
        self.items[item_id] = quantity

    def total(self, catalog):
        gross = Decimal("0.00")
        qualifies = False
        for item_id, quantity in self.items.items():
            if quantity <= 0:
                raise DomainError("Invalid quantity")
            product = catalog.require_active(item_id)  # authoritative record
            if product.current_price < Decimal("0.00"):
                raise DomainError("Invalid catalog price")
            gross += product.current_price * quantity
            qualifies = qualifies or product.bulk_qualifying

        rate = Decimal("0.75") if qualifies else Decimal("1.00")
        return (gross * rate).quantize(
            Decimal("0.01"), rounding=ROUND_HALF_EVEN
        )

def create_payment_intent(
    order_id, actor_id, catalog, repository, idempotency_key
):
    with repository.transaction() as tx:
        order = tx.orders.find_for_update(order_id)
        if not order or order.owner_id != actor_id:
            raise DomainError("Payment preconditions failed")
        existing = tx.payment_intents.find(order.id, idempotency_key)
        if existing:
            return existing
        if order.state != "CART" or not order.items:
            raise DomainError("Payment preconditions failed")
        amount = order.total(catalog)
        if amount <= Decimal("0.00"):
            raise DomainError("Payment amount must be positive")

        intent = tx.payment_intents.create_once(
            order_id=order.id,
            idempotency_key=idempotency_key,
            amount=amount,
        )
        order.state = "PAYMENT_PENDING"
        tx.orders.save(order)
        return intent

def request_dispatch(order_id, actor_id, repository):
    with repository.transaction() as tx:
        order = tx.orders.find_for_update(order_id)
        if (not order or order.owner_id != actor_id
                or order.state != "PAID"):
            raise DomainError("Dispatch preconditions failed")

        order.state = "DISPATCH_PENDING"
        tx.orders.save(order)
        tx.outbox.add_once(
            key=f"ship:{order.id}",
            event={"type": "SHIP_ORDER", "order_id": order.id},
        )
```

</details>

The payment function creates a durable, order-scoped intent instead of calling an external gateway while local state is still uncommitted. A worker can charge that intent with the same idempotency key, then reconcile the result in a transaction that locks the order, stores the gateway reference, and moves the order to `PAID`. If a crash occurs between the gateway response and local reconciliation, the durable intent can be retried without creating a second charge. The exact design still needs an explicit price-snapshot policy when catalog values may change during payment.

Dispatch likewise writes the `DISPATCH_PENDING` state and one outbox row in the same database transaction. A separate dispatcher publishes and retries that event; shipping success advances the order again through a reconciled transition. This is what gives an outbox its guarantee—calling a queue after an unrelated state update would preserve the original crash window. A complete system also needs authorization for support roles, address validation, failure handling, and defined cancellation and reversal paths.

The broader contract can be stated compactly. For command $C$, inputs $\vec{x}$, and authoritative state $S$:

$$
\{\mathrm{Preconditions}(\vec{x},S)\land \mathrm{Invariants}(S)\}\;C\;\{\mathrm{Postconditions}(S')\}
$$

This Hoare-style statement expresses the expected result when the command executes; it does not by itself guarantee atomic rollback. The implementation must separately ensure that a failed precondition or invariant aborts without a partial mutation and that the checks and commit share a transactional boundary. “Preconditions” might mean that the caller owns the order, every quantity is positive, the order remains payable, and the idempotency key has not been consumed. “Postconditions” might require one durable payment intent or reference and the corresponding server state.

### Replay, Duplication, and Race Safety

Many high-value operations are correct once and harmful twice. Payment, password reset, invitation acceptance, coupon redemption, approval, and fulfillment need explicit replay behavior. A one-time token should be consumed atomically. A repeated request carrying an idempotency key should return or reconcile the original result rather than create a second side effect. The server must define which retries are safe and which require a new authorization decision.

Testing should include sequential replay and controlled parallel submission. A route that appears safe under ordinary browsing may double-spend, issue two refunds, or create conflicting state when two requests pass the same precondition before either commits. Concurrency tests require conservative limits and synthetic records, because the goal is to establish whether an invariant can fail, not to generate operational disruption.

Recovery and cancellation paths deserve equal scrutiny. A cancellation that restores inventory but does not reverse a payment, or a payment retry that succeeds after an order is cancelled, can create inconsistencies attackers exploit. Security review must cover the entire lifecycle of the business object, including exceptional transitions and reconciliation jobs, rather than only the primary completion route.

### Testing Business Logic Requires Domain Knowledge

Generic scanners are good at recognizing syntax and known response signatures. They cannot infer, without a supplied model, whether a discount should survive a cart change or whether an approver may authorize their own request. Business-logic review begins by learning the feature's intended rules from documentation, code, product owners, and observed behavior.

For each high-value operation, identify the actors, authoritative inputs, mutable state, prerequisites, allowed transitions, limits, one-time values, and externally visible effects. Then invert assumptions deliberately. Omit fields that the interface always sends. Reorder steps. Repeat one-time actions. Submit zero, negative, fractional, extreme, and conflicting values. Change ownership, tenant, role, or object state. Remove data that originally justified a derived benefit. Send controlled parallel requests where concurrency is in scope.

Automation still helps when the invariant is known. Property-based tests can generate values around numeric boundaries. Model-based tests can explore permitted and forbidden state transitions. Differential tools can replay requests with alternate identities. The limitation belongs not to automation itself but to an unmodeled business intent: a scanner cannot prove a semantic violation if no one has told it what the valid semantics are.

## A Practical Method for Authorized Web Security Testing

The vulnerability classes differ in mechanics, yet a consistent assessment method applies across them. Effective testing maps trust boundaries, traces data and state to sensitive operations, states the expected security property, changes one condition at a time, and verifies the authoritative outcome. It also controls risk: testing authority does not justify unnecessary access, persistence, or disruption.

### Map Data, Identity, and State

Start by inventorying inputs and the systems that interpret them. Include query parameters, form fields, JSON properties, path segments, cookies, selected headers, uploaded names, outbound destinations, and values loaded indirectly from a database or queue. For each value, ask who controls it, how many times it is decoded or parsed, and where it is eventually used.

Map identity in parallel. Record how the application establishes the current user, tenant, roles, delegations, pending authentication state, and recent-authentication status. Distinguish values obtained from integrity-protected server state from claims repeated by the client. A field named user_id can be a harmless resource selector or a dangerous replacement for the session identity; its meaning depends on how the server uses it.

Finally, map state. Identify operations that create, approve, pay, dispatch, delete, recover, or change credentials. Record their prerequisites, current object states, one-time tokens, and side effects. State mapping reveals security-sensitive endpoints that do not look unusual at the HTTP layer and makes later testing purposeful rather than payload-driven.

This inventory should include alternate routes and representations. The same action may be reachable through a web form, JSON API, mobile endpoint, old versioned route, bulk interface, or background callback. A control applied to one path does not protect the others automatically. Method overrides, different content types, and framework exemptions can create equivalent operations with inconsistent enforcement.

### Combine External Behavior with Code-Level Tracing

Black-box testing shows what the deployed system actually does after reverse proxies, middleware, framework routing, and configuration take effect. Capture a legitimate request, change one property, and compare the result. Remove a token, replace an object identifier, change identity, omit a field, switch a method, reorder an operation, or substitute a controlled destination. Verify state rather than relying solely on response text.

White-box review explains why that behavior occurs and exposes paths that are difficult to discover externally. Trace untrusted values into database, shell, network, filesystem, template, and authorization sinks. Trace authenticated identity into object queries and policy decisions. Trace state from initial establishment through every terminal action. Look for parser disagreement, re-decoding, route exclusions, ad hoc checks, stale flags, and code paths that trust client-provided security facts.

Neither view is complete by itself. Source code can look safe while deployment configuration bypasses its middleware. A black-box denial can appear correct while a background side effect still occurs. Strong evidence connects the observed request, the enforcement point, and the resulting authoritative state.

### Test Properties, Not a Bag of Payloads

A payload is useful when it tests a named security property. For SQL injection, the property is that user data cannot change query structure. For command injection, it is that input cannot become shell syntax. For server-side fetching, it is that the final connected destination remains inside an explicit policy after parsing, resolution, and redirects. For browser security, it is that a cross-site context cannot read or trigger protected behavior without the required authority.

For identity and state, the properties are similarly direct: a factor response can complete authentication only for its bound pending user; a principal can act only on permitted objects; a terminal operation succeeds only from an allowed current state; a numeric input belongs to its entire domain; a repeated or concurrent request cannot violate a one-time or balance invariant.

Writing the property before the test improves both coverage and restraint. It reveals which boundary values and alternate paths matter, and it provides a stopping condition. Once a controlled test shows that the property fails and the agreed impact is established, additional extraction or destructive action rarely improves the finding.

### Verify Impact Safely

Professional evidence uses dedicated accounts, synthetic records, controlled callback infrastructure, conservative request rates, and the least harmful proof that demonstrates the failure. A benign internal status endpoint is preferable to an administrative deletion when testing server-side reachability. A test order is preferable to another customer's record when proving object-level authorization failure. A controlled state change is preferable to broad enumeration.

Timing and out-of-band observations require baselines and repetition because networks, queues, caches, retries, and rate controls introduce noise. A single slow response does not prove a timing oracle. A DNS interaction proves that some component resolved a name, but further analysis is needed before attributing the behavior to a particular sink or claiming internal reachability.

Assessment notes should record the initial state, request, identity, expected property, observed response, authoritative final state, and environmental assumptions. Remediation can then be retested against the same property, including alternate methods, content types, routes, identities, boundary values, and concurrency conditions relevant to the original failure.

## Cross-Cutting Engineering Principles

The most reusable defenses are architectural. They reduce the number of places where a developer must remember a fragile validation rule and make the remaining policy explicit enough to test.

### Keep Structure Separate from Data

Parameterized queries keep values out of SQL grammar. Native libraries avoid turning a filename or hostname into a shell command. Structured URL parsing separates scheme, host, and port before policy is applied. Filesystem-aware path APIs preserve component boundaries. The general principle is to use an interface that carries structure and data separately instead of concatenating text and hoping a deny-list finds every dangerous spelling.

Some values are inherently structural, such as a selected sort column or executable option. When they cannot be bound as ordinary values, map a small client choice to a server-defined constant. Do not copy arbitrary input into the structural position and rely on escaping.

### Prefer Positive, Exact Policies

An allow-list answers which destinations, origins, actions, transitions, or identifiers are permitted. A deny-list tries to enumerate an open-ended set of representations that should be rejected. Alternate IP notation, encoding, parser differences, subdomain tricks, shell syntax, and nested traversal sequences make the latter approach brittle.

Positive policy still requires canonical interpretation. Compare complete origins including scheme, host, and effective port. Resolve and evaluate every network address the fetcher may use. Apply path containment with filesystem component semantics. Evaluate roles, ownership, tenant, action, and state from authoritative data. When a value falls outside the declared policy, fail closed and record enough context to investigate without logging secrets.

### Keep Decisions Bound to Authoritative State and Use

Clients may carry opaque references to server state, but they should not be able to rewrite the facts that authorize an operation. Pending MFA identity, ownership, privilege, price, payment status, discount eligibility, and attempt counters are security-relevant. If the client submits a related value, the server must treat it as a claim and verify or recompute it.

Authenticated or signed client-side tokens can protect integrity, but their design still needs strict scope, audience, purpose, expiry, revocation behavior, and replay handling. An opaque server-side session is often simpler for intermediate authentication and transaction state. The right storage mechanism varies; the requirement that the client cannot choose a more favorable truth does not.

A confirmation page, disabled button, route guard, or earlier workflow step cannot protect an endpoint that performs the mutation without checking. Authorization, anti-CSRF validation, object state, and business prerequisites must be enforced immediately before the sensitive action, within the same trustworthy boundary as the write.

Broad middleware is valuable for universal requirements, but it should not erase object context. The application can centralize authentication and coarse role policy while domain services enforce ownership, tenant, state, and transaction-specific invariants. Every reachable method and alternate route must arrive at an equivalent decision.

Time separates a check from the fact it was meant to establish. DNS answers change, redirects select new destinations, symlinks can be replaced, object ownership changes, inventory moves, and concurrent transactions consume balances. Validate the final destination or current state as close as possible to the operation and bind the validated object to the operation so it is not silently re-resolved or reopened under different semantics.

Transactions, version checks, locks, safe handle-based APIs, pinned network connections, and per-hop redirect validation are different implementations of the same idea: the resource acted upon must be the resource that passed policy. A validation result detached from later use becomes stale evidence.

### Limit Blast Radius

Prevention controls sometimes fail. Database accounts should have only the permissions their queries require. Application processes should run under dedicated, unprivileged identities. Fetch-capable workers should have narrow egress and no unnecessary route to internal control planes or metadata services. Sensitive services should authenticate requests rather than trusting network location alone.

Least privilege does not make the original vulnerability acceptable, and it should not be offered as its sole remediation. It changes the maximum consequence when one boundary fails and makes exploit chains harder to complete. Segmentation, scoped service identities, constrained filesystem permissions, and restricted outbound access provide independent layers.

### Make Failures Observable

Denied authorization decisions, repeated authentication failures, rejected destinations, path escapes, unusual method use, and invalid state transitions are valuable security events. Logs should identify the decision and relevant opaque identifiers without recording plaintext passwords, one-time codes, recovery tokens, full session secrets, or sensitive URL credentials.

Observability supports both response and design improvement. Repeated denials can reveal abuse or a broken client integration. A sudden rise in invalid transitions may expose a race or deployment mismatch. Audit trails for administrative and cross-owner actions provide accountability. Alerts should be tuned to meaningful patterns so that high-volume noise does not hide the events that require investigation.

### Turn Invariants into Tests

Every important rule should appear in more than prose. Encode it in domain services, database constraints where appropriate, unit and integration tests, abuse cases, property-based tests, and deployment checks. Test default-deny behavior when a new route is introduced. Test that two peer identities cannot exchange object identifiers. Test numeric values on both sides of every boundary. Test replay and concurrent execution for one-time operations.

Security regression tests are most useful when they state the property and authoritative outcome. A test that merely expects status 403 may pass while a mutation still occurs. A stronger test verifies that the unauthorized request does not change the database, enqueue a job, send a message, or issue a token.

---

Web application security is ultimately the discipline of preserving meaning across trust boundaries. Data must remain data when it reaches an interpreter. A browser credential must not be mistaken for user intent. A valid session must not be mistaken for permission over every object. A client-reported state must not be mistaken for an accomplished payment, approval, or authentication step.

The strongest designs make those distinctions structural. They use parameterized and typed interfaces, exact positive policies, server-authoritative identity and state, default-deny authorization, complete input domains, transactional state changes, and least-privilege execution. They validate at the operation that matters and preserve the binding between what was checked and what is used.

Testing becomes clearer when it follows the same model. Map the data, identity, and state; state the invariant; challenge it through controlled alternate inputs, identities, routes, and timing; and verify the authoritative outcome. That approach finds vulnerabilities that a payload checklist misses while keeping evidence focused and safe.

No single control eliminates every failure. Security comes from aligned layers whose assumptions are explicit: authentication binds factors to an identity, authorization binds identity to action and object, and business logic binds each action to a valid domain and current state. When those bindings remain on the server and are enforced at the point of use, many seemingly unrelated web attacks become both easier to reason about and harder to exploit.
