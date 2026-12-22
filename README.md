# Atas de Treinamento

Aplicação web em HTML/JS puro integrada ao **Firebase (Cloud Firestore e Storage)** para cadastro de atas de treinamento, armazenamento de PDF (até 10 MB), geração de QR Code em PNG e consulta pública via `/?ata={codigo}`.

## O que já está pronto
- Banco de dados **Cloud Firestore** configurado (`feisty-crane-lx4wp` / `ai-studio-atasdetreinament-1c515e80-9a6a-4afd-89af-b109bbc49140`).
- Acesso simples ao painel com um único botão **Entrar** (sem login Google).
- Regras de segurança validadas e implantadas (`firestore.rules`) com validação estrita de schema, IDs, tamanhos e limites de leitura.
- Regras de Storage prontas para publicação (`storage.rules`).
- Fallback automático para armazenar PDFs reais em blocos na subcoleção `pdfChunks` do Firestore caso o bucket do Firebase Storage não esteja habilitado.
- `vercel.json` com cabeçalhos de segurança.

## Passos para publicar na Vercel (via GitHub)
1. Envie o repositório para o GitHub (incluindo `index.html`, `vercel.json`, `firestore.rules`, `storage.rules` e `firebase.json`).
2. Na Vercel, clique em **Add New → Project**, importe o repositório e faça **Deploy**.
3. *(Opcional — para usar Firebase Storage diretamente)* Ative o Storage no Console do Firebase e publique o conteúdo de `storage.rules` na aba **Storage → Rules** (ou rode `firebase deploy --only firestore:rules,storage`).
4. Abra o app publicado, clique em **Entrar**, cadastre uma ata de teste com PDF e valide o link/QR Code `/?ata={codigo}`.
