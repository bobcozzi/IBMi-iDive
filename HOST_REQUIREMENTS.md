# IBM i host requirements for iDive

[User Guide](USER_GUIDE.md) · [Downloads](README.md#downloads)

For desktop 1.1.4, start with the Remote Command and Database host servers.
Ask your IBM i administrator which host name, TLS setting and services to
use. Each additional feature below uses its own service. An SQL connection
can work even when a display or printer cannot connect.

## Services by task

| Task | IBM i service | TCP | TLS |
| --- | --- | ---: | ---: |
| CL, prompting and program calls | `*RMTCMD` / `as-rmtcmd` | 8475 | 9475 |
| SQL, results and database jobs | `*DATABASE` / `as-database` | 8471 | 9471 |
| Native IFS listings and file transfers | `*FILE` / `as-file` | 8473 | 9473 |
| Print server access for spooled file images | `*NETPRT` / `as-netprt` | 8474 | 9474 |
| Change an IBM i password | `*SIGNON` / `as-signon` | 8476 | 9476 |
| Interactive 5250 display and virtual printer sessions | Telnet | 23 | 992 |

These are the default ports. See [IBM’s TCP/IP port reference](https://www.ibm.com/support/pages/tcpip-ports-required-ibm-i-access-and-related-functions).

In **Connections → Security and Ports**, expand **Server Port Assignment**.
With `*AUTO`, iDive asks the Server Mapper (normally TCP 449) for each
host service and falls back to its standard port if lookup fails. With TLS,
it asks for the secure service name, such as `as-database-s`. Enter a port
from 1 through 65535 to bypass lookup for that service.

**Telnet TLS** controls both 5250 displays and virtual printers.
`*CONNECTION` follows **Secure (TLS)**. Use `*ON` or `*OFF` for a separate
choice. **Telnet Port** uses 992 with TLS or 23 without it when set to
`*AUTO`. Telnet does not use the mapper. Changing a port leaves TLS unchanged.
Explicit ports stay fixed when you switch TLS modes.

Clear an individual port to return to `*AUTO`. **Reset ports to defaults**
restores automatic selection for all ports and keeps both TLS choices.
Save the connection and reconnect.

## Before connecting

- Use an enabled IBM i profile with authority to the libraries, paths,
  queues and operations you need. The connection signs on to each host
  service it uses. A separate Signon Server connection is used for password changes.
- Select **Secure TLS** when your administrator has configured secure
  services. iDive requires TLS 1.2 or later for secure connections. Use
  the host name on the certificate and a trusted certificate chain.
  Check the certificate assignment for each affected service, including Telnet.
- On systems without the File Server, choose SQL in **Connections → IFS Options**
  where the required SQL services are available. For IBM i 7.2, plan on
  File Server access for IFS listings. IBM i release, installed PTFs and
  authority can affect individual functions.
- A printer session needs a suitable virtual device and output queue,
  plus authority to use them. Review the queue before starting a writer.
  A display session may require a manual sign-on even with Bypass Signon on.

## Isolating a problem

| Symptom | Check with your administrator |
| --- | --- |
| Initial connection times out | Verify the host name, VPN or route, Remote Command and Database services, and the ports for the selected TLS mode. |
| Secure negotiation fails or the connection closes early | Confirm that the service accepts TLS on that port. Verify the host name, certificate and trust chain. |
| Sign-on is rejected | Verify the profile, password status and host server exit rules before retrying. |
| SQL works but a folder fails | Check the selected IFS route, path authority and File Server or SQL service availability. |
| A spooled file lists but its image fails | Check Network Print access and the file’s data stream. |
| A 5250 display fails while SQL works | Check Telnet separately. Try a blank workstation ID if a fixed name is in use. |
| Password changes fail while ordinary connections work | Check the Signon Server and the profile’s password policy. |

For a support request, include the iDive version, operating system, IBM i release,
affected feature and message ID. Remove credentials, identifying host details and
customer data before sharing logs or screenshots.

### Binding directories

Expanding a binding directory in Object Explorer requires the
`QSYS2.BINDING_DIRECTORY_INFO` table function and authority to read the directory.
