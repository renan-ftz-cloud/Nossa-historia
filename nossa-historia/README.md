# Nossa história 💌

Um site romântico feito para a Samira. Ela toca no envelope "Para minha galega", ele se abre e aparece a nossa história:

- contador de tempo desde a primeira mensagem (24/04/2026, 11h50)
- linha do tempo com os nossos momentos (e a conversa do gelato)
- nossa trilha sonora: "Foi assim" (Sotam) e "Amor de Que" (Pabllo Vittar)
- 12 cartinhas para "Quando estiver triste" (o selo fica dourado depois de lida)
- 24 "Motivos que te amo"
- a dedicatória final, com chuva de corações

## Estrutura

```
nossa-historia/
├── index.html    → o site inteiro (textos, cores e funcionamento)
├── preview.png   → imagem que aparece ao mandar o link no WhatsApp
└── README.md     → este arquivo
```

## Como publicar no GitHub Pages

1. Crie um repositório público chamado `nossa-historia` no GitHub.
2. Envie os arquivos desta pasta (botão **Add file → Upload files**, arraste tudo e clique em **Commit changes**).
3. Vá em **Settings → Pages**.
4. Em **Branch**, escolha `main`, pasta `/ (root)`, e clique em **Save**.
5. Depois de 1 a 2 minutos, o site estará em:
   `https://renan-ftz-cloud.github.io/nossa-historia/`

Se o repositório tiver outro nome, troque `nossa-historia` nas linhas `og:url` e `og:image` do `index.html`.

## Como mudar os textos

Tudo fica no final do `index.html`, dentro do `<script>`:

- `marcos` → os cartões da linha do tempo
- `chat` → as mensagens da conversa do gelato
- `tristes` → as cartinhas de "Quando estiver triste"
- `motivos` → os motivos que te amo
- a dedicatória está no HTML, na seção `id="dedicatoria"`

Para mudar a data do contador, procure por `2026-04-24T11:50:00-03:00`.

## Testar no computador

Basta abrir o `index.html` no navegador (dois cliques no arquivo).
