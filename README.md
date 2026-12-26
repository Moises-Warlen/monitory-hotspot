# Monitory: Wi-Fi para lojas com MikroTik

Sistema para lojas que oferecem Wi-Fi aos clientes. Quem se conecta vê a marca, a propaganda e o cardápio da loja antes de navegar, e o dono acompanha tudo em um painel.

> Este repositório é a apresentação do projeto. O Monitory é um produto comercial, e o código fica em um repositório privado.

## O que o cliente vê no celular

Logo, propaganda, cardápio e cadastro opcional para receber promoções.

<img src="telas/celular.jpg" width="520" alt="Tela de entrada do Wi-Fi e cardápio no celular">

## O que a loja vê no painel

As telas usam uma loja e dados fictícios.

### Resumo com acessos e horários de pico

![Resumo com acessos e horários de pico](telas/resumo.png)

### Clientes cadastrados pelo Wi-Fi

![Lista de clientes cadastrados](telas/clientes.png)

### Bloqueio de aplicativos e sites

![Bloqueio de aplicativos e sites](telas/bloqueios.png)

### Cardápio

![Edição do cardápio](telas/cardapio.png)

### Painel na nuvem, com lojas, mensalidades e licenças

![Painel na nuvem com as lojas](telas/central.png)

## Como funciona

```mermaid
flowchart LR
  C[Celular do cliente] -->|Wi-Fi| R[MikroTik com Hotspot]
  R -->|internet liberada| I((Internet))
  P[Monitory no PC da loja] <-->|API do RouterOS| R
  R -->|registros de DNS| P
  N[Painel na nuvem] -.->|gera a chave de licença| P
```

1. O celular entra no Wi-Fi, e o MikroTik abre a tela da loja.
2. O cliente vê a propaganda, faz o cadastro se a loja pedir e navega pelo tempo definido.
3. O programa no PC da loja configura o roteador, mostra quem está conectado e gera os relatórios.
4. A rede dos clientes fica separada da rede do caixa.

## Tecnologias

| Parte | Tecnologias |
|---|---|
| Programa da loja | Node.js, SQLite, JavaScript, HTML e CSS |
| Roteador | MikroTik RouterOS 6: Hotspot, firewall, DNS e API |
| Painel na nuvem | Node.js, SQLite, Docker e Caddy |
| Licenças | Assinatura digital Ed25519 |
| Instalador para Windows | C e NSIS |

## Testes

A configuração do roteador e o painel foram testados em um MikroTik virtual (RouterOS 6.49.24), com clientes simulados: cadastro, login, separação das redes, bloqueio de aplicativo e reinício do roteador.

## Contato

Quer usar na sua loja ou conhecer o projeto? Fale comigo pelo [LinkedIn](https://www.linkedin.com/in/moiseswalen).

© 2026 Moises Warlen. Todos os direitos reservados.
