# Ecoleta Mobile

App em Flutter do Ecoleta, que mostra no mapa os pontos de coleta de lixo reciclável de Palmas (TO) e os materiais que cada um recebe.

## Sobre

O usuário pode entrar como visitante ou com conta. Na tela inicial ele vê os pontos de coleta em um mapa do OpenStreetMap, busca por material ou local, filtra por tipo de material e abre a rota até o ponto no Google Maps. Com login, pode conversar com o ponto de coleta pelo chat. Usuários administradores têm uma área própria com dashboard e cadastro de pontos, materiais e usuários.

Os dados vêm da API [ecoleta-quarkus](https://github.com/rafaelsdiniz/ecoleta-quarkus).

## Funcionalidades

- Boas-vindas com opção de entrar, criar conta ou continuar como visitante
- Login e cadastro; a sessão fica salva no aparelho (`shared_preferences`)
- Mapa com os pontos de coleta (`flutter_map` com OpenStreetMap)
- Busca por material ou local e filtro por material
- Botão "Como chegar", que abre a rota no Google Maps
- Lista de pontos de coleta e de materiais recicláveis, com dicas de descarte
- Chat entre o usuário e o ponto de coleta
- Perfil com edição dos dados
- Perguntas frequentes
- Área do administrador: dashboard com totais (pontos, materiais, usuários e mensagens), gestão de pontos de coleta, materiais e usuários, e atendimento dos chats

## Telas

| Tela | Arquivo |
| --- | --- |
| Boas-vindas | `welcome_screen.dart` |
| Login e cadastro | `login_screen.dart`, `register_screen.dart` |
| Início com mapa | `home_screen.dart` |
| Pontos de coleta | `collection_points_screen.dart` |
| Materiais | `materials_screen.dart` |
| Chats | `chat_list_screen.dart`, `chat_screen.dart` |
| Perfil | `profile_screen.dart`, `edit_profile_screen.dart` |
| Perguntas frequentes | `faq_screen.dart` |
| Administrador | `admin_home_screen.dart`, `admin_dashboard_screen.dart`, `admin_collection_points_screen.dart`, `admin_materials_screen.dart`, `admin_users_screen.dart`, `admin_chat_list_screen.dart`, `admin_chat_screen.dart` |

## Tecnologias

- Flutter (Dart SDK 3.9) com Material 3
- provider (estado de autenticação)
- http (chamadas à API)
- flutter_map e latlong2 (mapa)
- url_launcher (abrir o Google Maps)
- shared_preferences (sessão local)

## Como rodar

Pré-requisitos: Flutter SDK compatível com Dart 3.9 e um emulador ou aparelho Android/iOS (também roda na web).

```bash
git clone https://github.com/rafaelsdiniz/ecoleta-mobile.git
cd ecoleta-mobile
flutter pub get
flutter run
```

O endereço da API fica fixo no código, em `lib/config/api_config.dart` e `lib/services/api_service.dart` (constante `baseUrl`). Para usar uma API local, troque o valor nos dois arquivos; no emulador Android, o `localhost` do computador é `http://10.0.2.2:8080`.

## Estrutura

```
lib/
├── main.dart          # rotas e provider de autenticação
├── config/            # endereço e rotas da API
├── models/            # PontoColeta, Material, Usuario, Chat, Mensagem...
├── screens/           # telas do usuário e do administrador
└── services/          # api_service (REST) e auth_service (sessão)
```

## Projetos relacionados

- API (Quarkus): https://github.com/rafaelsdiniz/ecoleta-quarkus

---

Desenvolvido por [Rafael Diniz](https://www.rafaeldiniz.dev).
