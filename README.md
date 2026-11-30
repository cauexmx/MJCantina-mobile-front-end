# MJ Cantina — app de pedidos para a cantina do SENAI

Aplicativo mobile em **Flutter** para os alunos fazerem pedidos na cantina da escola pelo celular: o aluno se cadastra, vê o cardápio, monta o carrinho e paga com **Pix** ou cartão. Assim evita a fila no intervalo.

Projeto desenvolvido no curso **Técnico em Desenvolvimento de Sistemas — SENAI Osasco** (ago–dez/2024), em equipe de 4 pessoas.

<!-- PRINTS: adicionar aqui 3–4 capturas (login, home, carrinho, pagamento Pix) em docs/screenshots/
<p align="center">
  <img src="docs/screenshots/login.png" width="200">
  <img src="docs/screenshots/home.png" width="200">
  <img src="docs/screenshots/carrinho.png" width="200">
  <img src="docs/screenshots/pix.png" width="200">
</p>
-->

## Funcionalidades

- **Autenticação completa** com Firebase Auth: cadastro, login, verificação de e-mail, conclusão de cadastro, recuperação de senha e aceite dos termos de uso.
- **Cardápio** carregado do Cloud Firestore, com busca e layout responsivo.
- **Favoritos** salvos por usuário no Firestore.
- **Carrinho** com controle de quantidade e total calculado em tempo real (GetX).
- **Pagamento via Pix**: uma Cloud Function gera a cobrança no Mercado Pago, e o app mostra o QR Code e o código copia-e-cola.
- **Pagamento com cartão**: tokenização do cartão pela API do Mercado Pago (ambiente de teste).
- **Pedidos**: lista e detalhe de cada pedido.
- **Perfil e configurações** do usuário.

## Stack

| Camada | Tecnologias |
|---|---|
| App | Flutter, Dart |
| Estado e navegação | GetX |
| Backend (BaaS) | Firebase Auth, Cloud Firestore, Cloud Functions |
| Pagamentos | Mercado Pago (Pix e cartão, modo teste) |
| UI | Google Fonts, flutter_svg, animations, qr_flutter, mask_text_input_formatter |

## Estrutura

```
lib/
├── common/          # widgets reutilizáveis (app bars, botões, modais, inputs)
├── core/configs/    # tema (cores, fontes, ícones), configuração e controller de autenticação
├── data/models/     # serviços: autenticação, produtos, carrinho, favoritos e pagamento
├── domain/          # entidades
└── presentation/    # telas: splash, boas-vindas, autenticação, home, favoritos,
                     # carrinho, pagamento, pedidos, perfil e configurações
```

## Como rodar

Pré-requisitos: [Flutter](https://docs.flutter.dev/get-started/install) 3.x e um projeto Firebase com Authentication (e-mail/senha) e Firestore ativados.

```bash
git clone <url-deste-repositório>
cd MJCantina-mobile-front-end
flutter pub get

# Gere a configuração do seu próprio projeto Firebase
dart pub global activate flutterfire_cli
flutterfire configure

flutter run
```

> No Windows, o Flutter exige o **Modo de Desenvolvedor** ativado para compilar plugins (`start ms-settings:developers`).

## Equipe

Projeto desenvolvido por **Cauê Candido Pires**, **João Henrique Martins Genesio**, **Pedro Henrique de Oliveira** e **Giulia Santiago Barreto**.

### Minha contribuição (Cauê)

- Estrutura inicial do projeto e organização em camadas (`common`, `core`, `data`, `domain`, `presentation`).
- Componentes visuais base: app bars, bottom bar, botões e inputs.
- **Fluxo completo de autenticação**: login, cadastro, confirmação de e-mail, conclusão de cadastro, visibilidade de senha e aceite dos termos.
- Perfil e configurações do usuário.
- Integração da Home com o Firestore (listagem de produtos) e layout responsivo.
- Item do produto, carrinho e página de pagamento.

## Próximos passos

- [ ] Testes unitários e de widget
- [ ] CI com GitHub Actions (`flutter analyze` + `flutter test`)
- [ ] Versão web publicada no Firebase Hosting
- [ ] Mover as chaves do Mercado Pago para o backend e remover dependências sem uso
