# Security and limitations

Peer Assist is a consent-first prototype, not a general remote administration tool. Use only on a computer whose owner knowingly initiates the visible, short-lived session and confirms every operation. Only literal loopback or RFC1918 IPv4 and a specifically selected peer are supported. Do not expose the listener to the public Internet or use it for unattended access.

The helper and browser have separate session-scoped credentials. The browser can only open the exact owner-selected HTTPS page after a second local review. The prototype does not provide arbitrary shell execution, keyboard/mouse control, page or screen scraping, data collection, password/cookie access, account login or cloud relay. Windows sample settings are in-memory only, not file modifications.

If a transport or browser receipt is uncertain, inspect the owner's actual state rather than retrying a side-effecting request. A confirmed action already committed before revocation may remain committed. Invitation files are temporary; use the documented owner-private storage, never post invitations or tokens to public issues. Report security concerns with minimal reproducible synthetic details and without secrets, private addresses or personal data. Public source does not constitute an invitation to anyone's device.

The experimental binaries are not Apple-notarized or Windows Authenticode signed. Do not disable platform protections. Verify source and artifact checksums, and use local builds if protections require trusted signing.
