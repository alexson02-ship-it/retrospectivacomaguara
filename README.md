# Minha Retrospectiva 2026 — Guará Crono

Site estático, pronto para publicar. Arquivos:

- `index.html` — a página inteira (busca, página do atleta, cards 9:16 para stories e estatísticas)
- `athletes.json` — os dados de todos os atletas de 2026 (gerados a partir da cronometragem da Guará Crono). **Nunca publique com o campo `cpf`.**
- `logo.png` — logo da Guará Crono usada na página e nos cards

Não precisa de servidor, banco de dados nem build: é só subir os dois arquivos juntos, na mesma pasta, em qualquer hospedagem de site estático (GitHub Pages, Netlify, Vercel, ou até o seu próprio servidor).

## Testar localmente antes de publicar (opcional)

Com Python instalado, dentro desta pasta:

```
python3 -m http.server 8000
```

Depois abra `http://localhost:8000` no navegador. (Abrir o `index.html` direto com duplo clique não funciona, porque o navegador bloqueia o `fetch` do `athletes.json` em arquivos locais — precisa de um servidor, mesmo que local.)

## Atualizar os dados no futuro

Quando a Guará Crono cronometrar novas provas e quiser atualizar a retrospectiva, é só gerar um novo `athletes.json` (mesmo formato) e substituir este arquivo — o `index.html` não muda.
