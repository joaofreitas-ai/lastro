# Lastro

App web de consciência financeira, instalável no celular (PWA). Mostra quanto dinheiro está realmente livre depois de separar o que já tem destino, como a fatura do cartão.

**Acesse:** https://joaofreitas-ai.github.io/lastro/

## Ideia central

- **Saldo livre:** o que sobra de verdade para gastar.
- **Fatura:** o que já está comprometido no cartão.
- **Cofrinho:** dinheiro reservado para pagar a fatura, que sai do saldo livre assim que é separado.

## Como foi feito

- Um único `index.html` com JavaScript puro, mais `manifest.webmanifest` e `sw.js` para instalar na tela de início e funcionar offline.
- Os dados ficam no armazenamento local do próprio aparelho. Não há servidor nem conta.
- Responsivo para celular e publicado no GitHub Pages.

## Status

MVP em teste com um grupo de usuários. As versões seguintes saem do feedback desse grupo.
