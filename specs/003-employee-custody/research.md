# Decisions

- The shared vault has an individual owner and a common unlock code. Keep its semantics intact. A separate company namespace avoids broadening existing access.
- Use the server's verified OIDC assurance deadline. An ordinary session can carry an infinite deadline when no assurance policy is configured. Refuse that case for managed access.
- Use the application's protected file mechanism for the initial company custody adapter. Include only a public key in the client encryption descriptor. This makes the custody process trusted and excludes a storage-only operator. A separate managed key service is a deployment consideration.
- Resolve group eligibility at use and transfer. A single wrapped revision avoids distributing copies to former employees. Retry a batch per item.
