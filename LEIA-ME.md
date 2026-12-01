# Site: 3 funções gratuitas do WhatsApp Business (Vectra Mídia)

Site estático de uma página. Não precisa instalar nada nem configurar build.

## O que tem na pasta

- `index.html`: o site inteiro (textos, estilo e funcionamento).
- `assets/video/`: os 3 vídeos demonstrativos, já cortados, sem áudio e comprimidos.
- `assets/img/`: logo, personagem, telas do app e imagem de compartilhamento.
- `material/resumo-aula-whatsapp-business-vectra.pdf`: o PDF que o botão "Baixar" entrega.

## Como publicar na Vercel

Opção 1, pelo GitHub (recomendado):
1. Crie um repositório no GitHub e envie o conteúdo desta pasta.
2. Na Vercel, clique em "Add New › Project" e importe o repositório.
3. Em "Framework Preset", deixe "Other". Não preencha comando de build.
4. Clique em "Deploy".

Opção 2, pelo terminal:
1. Abra o terminal dentro desta pasta.
2. Rode `npx vercel` e siga as perguntas. Para publicar no endereço final, rode `npx vercel --prod`.

## Botão "Falar com a Vectra Mídia"

O botão fica escondido até você colocar o link. No `index.html`, procure por `LINK_CONTATO` e cole o link entre as aspas, por exemplo:

    const LINK_CONTATO = "https://wa.me/5586999999999";

## Para testar no computador

Dê dois cliques no `index.html`. Tudo funciona, inclusive os vídeos e o download do PDF.
