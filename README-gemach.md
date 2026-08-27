# 🕯️ Gemach da Sinagoga — sistema de empréstimo de itens

Aplicativo para a gestão do gemach (acervo comunitário de empréstimo) da sinagoga:
as gerentes cadastram os itens, aprovam pedidos, registram devoluções e controlam os
pagamentos; as usuárias solicitam itens para seus eventos e acompanham tudo pelo celular.

Interface totalmente em **português (Brasil)**.

## Como usar

Basta abrir o arquivo **`gemach.html`** no navegador (duplo clique) ou publicá-lo em
qualquer hospedagem estática (GitHub Pages, Netlify, etc.). Não há instalação, servidor
nem dependências — é um único arquivo HTML.

## Como instalar no celular

Para virar um ícone na tela do celular, o arquivo precisa estar **publicado em um endereço
`https://`** (GitHub Pages, Netlify, Vercel, Google Drive não serve). Abra esse endereço no
celular e:

- **iPhone / iPad (Safari):** botão Compartilhar → **Adicionar à Tela de Início**.
- **Android (Chrome):** menu ⋮ → **Instalar aplicativo** (ou "Adicionar à tela inicial").

O app abre em tela cheia, sem a barra do navegador, com ícone e nome próprios — igual a um
aplicativo instalado. Ele funciona offline depois de aberto uma vez, porque tudo está dentro
do próprio arquivo.

> Abrir o arquivo direto do celular (por WhatsApp, e-mail ou "Arquivos") funciona para usar,
> mas **não** permite instalar como aplicativo — para isso é preciso o endereço `https://`.

## Quem é gerente

Toda conta nova criada na tela inicial entra como **usuária**. Para promover alguém:
entre com uma conta de gerência → aba **Usuárias** → botão **Tornar gerente** na linha da
pessoa. Ela passa a ver toda a área da gerência no próximo acesso e recebe um aviso no
sistema. O mesmo botão desfaz a promoção, e ninguém consegue alterar o próprio perfil (para
que nunca fique um gemach sem gerente). A primeira gerente é a conta de demonstração
`gerente@gemach.com` — entre com ela e troque a senha em **Meu perfil**.

### Acessos de demonstração

| Perfil | E-mail | Senha |
| --- | --- | --- |
| Gerência | `gerente@gemach.com` | `gemach123` |
| Usuária | `sara@exemplo.com` | `123456` |

Novas contas criadas pela tela "Criar conta" entram como **usuária**. Uma gerente pode
promover qualquer conta a gerente em **Usuárias → Tornar gerente**.
Altere a senha da conta de gerência em **Meu perfil** antes de usar de verdade.

## O que o sistema faz

**Área da gerência**
- **Painel** — pedidos aguardando, empréstimos em aberto, atrasos, itens disponíveis e valores a receber.
- **Itens** — cadastro com nome, categoria, descrição, foto e status; busca e filtros por categoria e status.
- **Solicitações** — detalhes completos (solicitante, evento, local, datas, fotos dos itens), aprovar, recusar com motivo e adicionar observações.
- **Empréstimos** — itens que estão fora e registro de devolução item a item (bom estado / precisa de limpeza / danificado).
- **Pagamentos** — taxa automática de **R$ 300,00** por pedido aprovado, cobrança adicional por dano, baixa de pagamento (data, valor e observação) e relação de quem ainda deve.
- **Relatórios** — itens mais emprestados, usuárias mais frequentes, datas de maior procura, totais financeiros e histórico completo.
- **Usuárias** — perfis, contatos, quantidade de empréstimos e valores em aberto.
- **Exportar** — planilhas `.csv` (abrem no Excel e no Google Planilhas) de itens, empréstimos, pagamentos e usuárias, além da cópia de segurança em JSON.
- **Configurações** — nome do gemach, valor da taxa, contatos da gerência, backup e restauração.

**Área da usuária**
- Início com resumo, próxima devolução e contato da gerência.
- Catálogo dos itens do gemach com busca e filtros.
- Novo pedido: nome do evento, local, data de retirada, data prevista de devolução, vários itens e observações.
- Meus pedidos com a situação de cada um (aguardando, emprestado, devolvido, recusado).
- Meus pagamentos, com o que está em aberto, o que já foi pago e como falar com a gerência.
- Meu perfil (nome, telefone, troca de senha).

**Notificações** (sino no topo, para os dois perfis): pedido aprovado ou recusado,
lembrete de devolução 1–2 dias antes, aviso de atraso, nova cobrança e pagamento registrado.

## Onde os dados ficam guardados

Os dados são gravados no **`localStorage` do próprio navegador**, no aparelho de quem usa.
Isso mantém o app simples e sem custo, mas significa que:

- cada dispositivo/navegador tem a sua própria base — os dados **não são sincronizados** entre a gerente e as usuárias automaticamente;
- limpar os dados do navegador apaga tudo;
- as senhas ficam guardadas como hash SHA-256 com sal, mas a proteção é local: não substitui um servidor com autenticação de verdade.

Por isso existe **Exportar → Baixar cópia (JSON)**: faça o backup com regularidade e use
"Restaurar cópia" para levar os dados a outro aparelho.

Para uso compartilhado de verdade (todas vendo os mesmos dados em tempo real, login com
Google, envio de e-mails), o próximo passo é ligar o app a um back-end — por exemplo
Firebase/Supabase — trocando as funções `carregarDB()` e `salvarDB()` por chamadas ao
serviço. A estrutura de dados já está pronta para isso.
