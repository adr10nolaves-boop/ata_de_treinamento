# Security Specification — Atas de Treinamento

## 1. Data Invariants
1. Every document in `/treinamentos/{codigo}` uses a 32-character lowercase hexadecimal ID (`^[a-f0-9]{32}$`) matching `data.codigo`.
2. Only signed-in users with a verified email (`request.auth.token.email_verified == true`) can create trainings, and `data.ownerId` must equal `request.auth.uid`.
3. `criadoEm` must equal `request.time` (server timestamp) on create.
4. No shadow/ghost fields are allowed (`hasAll` + `hasOnly`).
5. Official trainings are immutable (`allow update: if false`). Deletion is restricted to the creator (`ownerId`) or a verified admin.
6. Public QR Code access allows `get` on `/treinamentos/{codigo}` and read of its `/pdfChunks` subcollection strictly for a valid 32-hex `codigo` whose parent document exists.
7. Listing `/treinamentos` requires authentication with a verified email and strictly enforces `resource.data.ownerId == request.auth.uid || isAdmin()`.
8. Every `/treinamentos/{codigo}/pdfChunks/{chunkId}` write enforces the Master Gate against the parent document (`ownerId == request.auth.uid`), validates `chunkId` as `0..24`, and bounds `data` to `<= 700000` characters.
9. `participantes` is strictly bounded to `<= 500` entries and checks `participantes[0] is string` when non-empty.
10. `arquivoTamanho` is bounded to `1..10485760` bytes (10 MB) and `storageMode` is restricted to `'storage'` or `'firestore'`.

## 2. Dirty Dozen Malicious Payloads (All Expected: PERMISSION_DENIED)
1. **Unauthenticated Create:** POST `/treinamentos/{validHex}` with no auth token.
2. **Unverified Email Create:** Create with `email_verified: false` even if email matches admin.
3. **Identity Spoofing:** Authenticated user sets `ownerId: "other-user-uid"`.
4. **Shadow Field Injection:** Valid payload plus `"isAdmin": true` or `"verified": true`.
5. **ID Poisoning:** Document ID is `"../../bad"` or a 1,500-character string.
6. **Code Mismatch:** Document ID `{hexA}` with body `codigo: "{hexB}"`.
7. **Client Timestamp Forgery:** `criadoEm: "2020-01-01T00:00:00Z"` instead of `request.time`.
8. **Oversized File Metadata:** `arquivoTamanho: 50000000` (> 10 MB) or `chunkCount: 99`.
9. **Invalid Storage URL:** `storageMode: "storage"`, `arquivoUrl: "https://evil.example/a.pdf"`.
10. **Array Poisoning:** `participantes: [12345]` (non-string first element) or `501` items.
11. **Unauthorized Update / Tampering:** Owner attempts to modify `titulo` or `arquivoUrl` after QR Code issuance.
12. **Orphaned / Cross-Owner PDF Chunk:** User B attempts to write `/treinamentos/{userACodigo}/pdfChunks/0`.
