# PhoneTunnel for Windows

Routes this PC's IPv4 TCP traffic through an Android phone over USB.

Downloads are on the [Releases page](https://github.com/TheMudd1992/PhoneTunnel-Windows/releases).

The phone side is the PhoneTunnel Android app.


## Troubleshooting: .NET assembly loading error

If Connect reports “An attempt was made to load an assembly from a network location”, Windows may have marked the downloaded ZIP or its bundled Resolver.dll as originating from the internet.

Download the official ZIP from the Releases page, verify its published SHA-256 digest, right-click the ZIP in File Explorer, select Properties, enable Unblock (if available), and extract the entire archive into a new local folder. Launch PhoneTunnel.exe from that folder. Do not disable .NET security policy globally or unblock untrusted downloads.

The proposed v1.0.1 package checks the bundled resolver against its expected SHA-256 before unblocking that specific DLL. See [the maintenance patch and release checklist](docs/resolver-motw-fix.md). The existing v1.0.0 release is unchanged.
