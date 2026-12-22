# Chinesium X99 SecureBoot Patcher v0.968

- The Windows downloader now uses the Windows certificate chain engine to verify HTTPS connections, including GitHub release redirects.
- Download errors identify the failing hostname. Session logs record redirects and verified certificate issuers when available.

Tool downloads still have to match their pinned sizes and SHA-256 hashes before installation.
