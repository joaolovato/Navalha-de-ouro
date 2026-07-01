# Barbearia Tio Black — Site

Site institucional em Vite (vanilla JS/HTML/CSS), 100% responsivo, com as cores
da logo (preto + dourado).

## Como rodar

```bash
npm install
npm run dev
```

Abra o endereço que aparecer no terminal (normalmente http://localhost:5173).

## Como gerar a versão de produção

```bash
npm run build
```

Os arquivos finais ficam na pasta `dist/`, prontos para subir em qualquer
hospedagem (Vercel, Netlify, Hostinger, cPanel etc).

## O que você precisa trocar antes de publicar

Busque pelo arquivo `index.html` e ajuste:

- **WhatsApp**: troque `5500000000000` (nos links `wa.me`) pelo número real,
  no formato `55DDDNÚMERO`, sem espaços ou símbolos.
- **Endereço**: seção "Endereço & contato" (`Rua Exemplo, 123...`).
- **Telefone exibido**: `(00) 00000-0000`.
- **Instagram**: `@barbeariatioblack` e o link `https://instagram.com`.
- **Mapa**: o `src` do `<iframe>` do Google Maps — troque `Rua+Exemplo+123`
  pelo endereço real (ou gere um link de "Incorporar mapa" direto no Google Maps).
- **Preços e horários**: seções "Serviços" e "Funcionamento".

## Estrutura

```
├── index.html        → toda a estrutura e o texto do site
├── src/
│   ├── style.css      → cores, tipografia e responsividade
│   └── main.js        → menu mobile, ano automático no rodapé, animações de entrada
└── public/
    └── logo.png        → a logo que você enviou
```
