# Evolution API da Elysium

Evolution API 2.3.8 oficial + uma rota a mais, para a régua do funil pôr o grupo na comunidade do WhatsApp:

`POST /group/linkCommunity/{instância}?groupJid=<grupo>@g.us` com `{"communityJid": "<comunidade>@g.us"}`

Usa o `communityLinkGroup` do Baileys. O número precisa ser admin do grupo e da comunidade.
Imagem: `ghcr.io/helderkasuya-elysium/evolution-api:2.3.8-comunidade` (gerada pelo workflow ao subir na branch `elysium-comunidade`).
Para atualizar a Evolution: refazer estes 5 arquivos sobre a tag nova (ver o commit desta branch).
