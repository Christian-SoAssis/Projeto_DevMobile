# 🐾 Enlace — Rede de Adoção de Animais

[![Expo SDK](https://img.shields.io/badge/Expo-SDK%2058-black?style=flat-square)](https://expo.dev)
[![React Native](https://img.shields.io/badge/React%20Native-0.88-blue?style=flat-square)](https://reactnative.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-~5.9-blue?style=flat-square)](https://www.typescriptlang.org)
[![Supabase](https://img.shields.io/badge/Supabase-Auth%2FPostgreSQL%2FStorage-green?style=flat-square)](https://supabase.com)
[![Licença](https://img.shields.io/badge/Licença-MIT-lightgrey?style=flat-square)](LICENSE)

Aplicativo mobile para conectar pessoas interessadas em adotar cães e gatos a animais disponíveis para adoção, com foco em experiência offline-first, geolocalização e moderação de anúncios.

Desenvolvido para a disciplina de **Desenvolvimento Mobile (DevMobile)**.

---

## 📱 Sobre o projeto

O **Enlace** é uma rede de adoção de animais que permite:

- Usuários cadastrarem anúncios de cães e gatos para adoção, com fotos e informações de saúde.
- Interessados navegarem por animais disponíveis, filtrarem por espécie, porte e localização, e enviarem manifestações de interesse.
- Adotadores e anunciantes acompanharem o fluxo de adoção em até 4 etapas (enviada → em análise → visita combinada → concluída/recusada).
- Administradores moderarem anúncios (ocultar/exibir), com propagação delta via tombstones e sincronização offline.

O app funciona **offline-first**: dados são persistidos localmente em SQLite e sincronizados com o Supabase quando a conexão é restabelecida.

---

## 🖼️ Demonstração / Telas

> Adicione aqui prints ou um GIF do app em execução.

| Telas públicas | Telas autenticadas | Mapa e anúncios |
|---|---|---|
| `<!-- imagem -->` | `<!-- imagem -->` | `<!-- imagem -->` |

---

## ✨ Funcionalidades principais

- Cadastro e login de usuário (usuário comum e admin)
- Criação de anúncios de animais para adoção (até 4 fotos por anúncio)
- Upload de fotos para o Supabase Storage (bucket `animal-photos`)
- Listagem de animais disponíveis com filtros por espécie, porte e interesses
- Mapa com animais próximos (raio de até ~10 km) usando geolocalização
- Favoritar e desfavoritar animais
- Envio de manifestação de interesse na adoção com fluxo de 4 etapas
- Perfil do usuário com bio, interesses e avatar
- Moderação de anúncios (ocultar/exibir) com tombstones para sincronização delta
- Abordagem offline-first (SQLite local + sincronização com Supabase)
- Compartilhamento de anúncios (expo-sharing)
- Geração de PDF de anúncios (expo-print)

---

## 🛠️ Stack de tecnologias

| Camada | Tecnologia |
|---|---|
| Framework | Expo SDK ~58 |
| Mobile | React Native 0.88.1 |
| Linguagem | TypeScript ~5.9 |
| Navegação | expo-router (rotas baseadas em arquivo, typed routes) |
| Backend | Supabase (Auth, PostgreSQL, Row Level Security, Storage) |
| Banco local | expo-sqlite |
| Armazenamento seguro | expo-secure-store |
| Mapas e localização | react-native-maps + expo-location |
| Mídia | expo-image-picker, expo-camera, expo-print, expo-sharing |
| Conectividade | @react-native-community/netinfo |
| Testes | Jest + @testing-library/react-native |
| Arquitetura | Limpa / Hexagonal (`src/{domain, application, adapters, infrastructure}`) |

---

## 📁 Estrutura de pastas

```
enlace-rede-adocao/
├── app/                              # Rotas do expo-router
│   ├── _layout.tsx                   # Layout raiz (providers, status bar, stack)
│   ├── index.tsx                     # Redireciona para /(tabs)
│   ├── (public)/                     # Telas públicas (sem autenticação)
│   ├── (protected)/                  # Telas autenticadas
│   ├── (tabs)/                       # Navegação por abas
│   └── animal/                       # Telas de anúncios de animais
├── src/
│   ├── domain/                       # Entidades, value objects, ports e serviços de domínio
│   ├── application/                  # Casos de uso, ports de aplicação, tratamento de fotos
│   ├── adapters/                     # Auth, componentes, contextos, hooks, demo, logging, pdf, sync, tema
│   └── infrastructure/               # Composition root, banco local (SQLite), device, Supabase
├── supabase/
│   └── init.sql                      # Schema idempotente, triggers, RLS e bucket de Storage
├── docs/                             # Documentação de arquitetura, análise, validação, critérios
├── .env.example                      # Exemplo de variáveis de ambiente
├── app.json                          # Configuração do Expo
├── jest.config.js                    # Configuração do Jest
├── tsconfig.json                     # Configuração do TypeScript
└── package.json                      # Dependências e scripts
```

---

## 🗺️ Rotas de navegação (expo-router)

O app usa **expo-router** com rotas baseadas em arquivo e `typedRoutes` habilitados:

| Grupo de rotas | Descrição |
|---|---|
| `(public)/` | Telas acessíveis sem autenticação (landing, cadastro, login) |
| `(protected)/` | Telas que exigem usuário autenticado (perfil, criar anúncio, favoritos) |
| `(tabs)/` | Navegação principal por abas (início, mapa, perfil) |
| `animal/` | Detalhes de anúncios e fluxos relacionados a animais |

O `_layout.tsx` raiz envolve a aplicação com `RepositoriesProvider`, `AuthProvider` e `AutoSync`.

---

## 🗄️ Banco de dados e Supabase

O arquivo `supabase/init.sql` define o schema idempotente do projeto:

### Tabelas principais

| Tabela | Descrição |
|---|---|
| `users` | Perfis de usuário vinculados ao `auth.users` (comum ou admin) |
| `animals` | Anúncios de animais (aggregate root) |
| `animal_photos` | Fotos dos animais (máx. 4 por anúncio no domínio) |
| `animal_tombstones` | Registro de exclusões/ocultações para sincronização delta |
| `favorites` | Favoritos do usuário (chave composta `user_id + animal_id`) |
| `adoption_interests` | Manifestações de interesse com fluxo de 4 etapas |

### Segurança

- **Row Level Security (RLS)** habilitado em todas as tabelas públicas.
- Políticas granulares de select, insert, update e delete por dono/administrador.
- Bucket `animal-photos` no Supabase Storage com upload restrito ao dono da pasta (UID do usuário).

---

## 📴 Offline-first e sincronização

O Enlace adota uma abordagem **offline-first**:

1. **Leitura:** dados são lidos primeiro do SQLite local.
2. **Escrita:** alterações são salvas localmente e enfileiradas para sincronização.
3. **Sincronização:** o módulo `AutoSync` envia as alterações pendentes para o Supabase quando a conexão retorna (monitorado via `netinfo`).
4. **Tombstones:** exclusões e ocultações de anúncios são propagadas via tabela `animal_tombstones` para evitar dados órfãos nos dispositivos offline.

---

## 📍 Mapas e localização

- `react-native-maps` para exibição de animais no mapa.
- `expo-location` para obtenção da localização aproximada do usuário.
- Raio de busca padrão: até **10 km**.
- A localização é usada para preencher bairro/cidade do anúncio e filtrar animais próximos.

---

## 📸 Mídia e permissões

| Recurso | Biblioteca |
|---|---|
| Selecionar foto da galeria | expo-image-picker |
| Tirar foto com câmera | expo-camera |
| Compartilhar anúncio | expo-sharing |
| Gerar PDF do anúncio | expo-print |

---

## 🧪 Testes

O projeto utiliza **Jest** com `@testing-library/react-native`. Os testes estão localizados em `src/__tests__/`.

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

---

## 👥 Autores / Créditos

Desenvolvido como projeto da disciplina de **Desenvolvimento Mobile (DevMobile)**.

- Stack: Expo, React Native, TypeScript, Supabase
- Documentação adicional: pasta `docs/`