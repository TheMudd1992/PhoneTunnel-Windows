# Resolver download-marker hotfix (proposed v1.0.1)

The repository currently contains documentation rather than the build source. Apply the following patch to the released PhoneTunnel/Session.ps1 and to the corresponding upstream source before building future versions.

Replace:

```powershell
    Add-Type -Path (Join-Path $PSScriptRoot 'Resolver.dll')
```

with:

```powershell
    $resolverPath=Join-Path $PSScriptRoot 'Resolver.dll'
    try {
        $expectedHash='2034cd69145c010e6174aa1372eefa5155dd006cdd70dd779123cec85ed35185'
        if ((Get-FileHash -LiteralPath $resolverPath -Algorithm SHA256 -ErrorAction Stop).Hash -ne $expectedHash) {
            throw 'Resolver.dll integrity check failed. Download a fresh official release.'
        }
        Unblock-File -LiteralPath $resolverPath -ErrorAction Stop
        Add-Type -LiteralPath $resolverPath -ErrorAction Stop
    } catch {
        throw ('Unable to load bundled DNS resolver. Extract the entire official ZIP to a local folder and try again. Details: ' + $_.Exception.GetBaseException().Message)
    }
```

The hash is specific to the Resolver.dll in the v1.0.0 release, whose ZIP SHA-256 is 8658d77a1d4593f7162a60fb8e6e2d78c5a56ceecae1880364f67ad17684c501. Update the expected hash from the trusted build output whenever the DLL changes. This check does not authenticate the entire package; users must obtain the official archive.

## Release candidate

PhoneTunnel-Windows-x64-v1.0.1.zip SHA-256:

`567666d76c0e425495ec147e2c967b84a67cd599807f4c2cfc251ff3a3ff8b9d`

Only Session.ps1 and README.txt differ from v1.0.0. Archive integrity and unchanged binaries were checked, but Windows execution has not been tested.

## Windows validation before publishing

- Download and extract a ZIP retaining the internet zone marker on Windows 10/11.
- Confirm the resolver loads and the USB SOCKS5 tunnel connects, DNS resolves, and HTTP forwarding works when enabled.
- Confirm disconnect removes routes and forwards.
- Confirm an altered resolver fails the hash check and is not unblocked.
- Confirm an already-unblocked official copy still connects.

## Proposed release notes

Fix a .NET Framework assembly load failure caused by the Windows download marker on the bundled DNS resolver. Verify the bundled resolver SHA-256 before unblocking it, improve diagnostic messages, and add troubleshooting guidance. No executable or third-party binary changes.

Publish the tested ZIP as a new v1.0.1 release, retaining v1.0.0. This document does not publish a release.
