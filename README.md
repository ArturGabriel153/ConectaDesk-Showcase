![ConectaDesk](preview.jpg)

# ConectaDesk

**Acesso remoto próprio, direto de um computador ao outro.**

Versão 1.3. [Ver a página](https://arturgabriel153.github.io/ConectaDesk-Showcase/), [ver o portfólio](https://portifolio-pessoal-puce-chi.vercel.app).

## O problema

Atender uma loja a distância dependia de ferramenta de terceiros, com limite de uso, propaganda e a tela da empresa passando pelo servidor de outra pessoa.

## A solução

Um aplicativo instalável que mostra e controla a tela de outro computador. A imagem vai direto entre as duas máquinas, e quem recebe escolhe o que permitir em cada sessão.

| 13 ms | 52 | 9 |
|:---:|:---:|:---:|
| de compressão por quadro | verificações automatizadas | dígitos no ID |

## Telas

Telas do próprio sistema, com dados fictícios.

<img src="imagens/01.jpg" alt="Tela inicial, com o ID do computador">

*Tela inicial, com o ID do computador*

<img src="imagens/02.jpg" alt="Sessão aberta, com as medidas da conexão">

*Sessão aberta, com as medidas da conexão*

<img src="imagens/03.jpg" alt="Pedido de acesso com as permissões" width=260>

*Pedido de acesso com as permissões*

## O que ele faz

- **ID de nove dígitos.** Fixo por computador, fácil de ditar por telefone.
- **Permissões por sessão.** Teclado e mouse, área de transferência, som e bloqueio local.
- **Tela de login e administrador.** Alcança as janelas protegidas do Windows, onde programa comum é barrado.
- **Arquivos e imagens.** Copiar de um lado e colar do outro.
- **Qualidade automática.** A imagem se ajusta à conexão durante a sessão.
- **Conversa embutida.** Quem atende e quem é atendido se falam ali mesmo.

## O caminho

```mermaid
flowchart LR
    e0["ID informado"] --> e1
    e1["Pedido com recado"] --> e2
    e2["Pessoa aceita"] --> e3
    e3["Conexão direta"] --> e4
    e4["Sessão encerrada"]
```

## Decisões de projeto

### O servidor só apresenta

Ele ajuda as duas pontas a se encontrarem. A imagem, o teclado e a conversa seguem por WebRTC de um PC ao outro.

### H.264 na placa de vídeo

Trocar a compressão por software pela de hardware derrubou o atraso: 13 ms por quadro.

### Teclado e mouse em C#

Um programa pequeno e nativo faz a entrada, sem módulo externo que quebra a cada versão do Electron.

## Tecnologias

Electron, WebRTC, C# e .NET, Node.js, WebSocket, coturn.

## Sobre este repositório

Aqui está só a página de apresentação, em HTML, CSS e JavaScript puro. Para ver no computador, abra o `index.html`. O código do sistema é privado, e nenhum dado mostrado é real.

Feito por [Artur Gabriel](https://portifolio-pessoal-puce-chi.vercel.app).
