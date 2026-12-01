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

- [x] Cadastro e login de usuário (usuário comum e admin)
- [x] Criação de anúncios de animais para adoção (até 4 fotos por anúncio)
- [x] Upload de fotos para o Supabase Storage (bucket `animal-photos`)
- [x] Listagem de animais disponíveis com filtros por espécie, porte e interesses
- [x] Mapa com animais próximos (raio de até ~10 km) usando geolocalização
- [x] Favoritar e desfavoritar animais
- [x] Envio de manifestação de interesse na adoção com fluxo de 4 etapas
- [x] Perfil do usuário com bio, interesses e avatar
- [x] Moderação de anúncios (ocultar/exibir) com tombstones para sincronização delta
- [x] Abordagem offline-first (SQLite local + sincronização com Supabase)
- [x] Compartilhamento de anúncios (expo-sharing)
- [x] Geração de PDF de anúncios (expo-print)

---

## 🛠️ Stack de tecnologias

| Camada | Tecnologia |
|---|---|
| Framework | [Expo SDK ~58](https://expo.dev) |
| Mobile | [React Native 0.88.1](https://reactnative.dev) |
| Linguagem | [TypeScript ~5.9](https://www.typescriptlang.org) |
| Navegação | [expo-router](https://docs.expo.dev/router/) (rotas baseadas em arquivo, typed routes) |
| Backend | [Supabase](https://supabase.com) (Auth, PostgreSQL, Row Level Security, Storage) |
| Banco local | [expo-sqlite](https://docs.expo.dev/versions/latest/sdk/sqlite/) |
| Armazenamento seguro | [expo-secure-store](https://docs.expo.dev/versions/latest/sdk/securestore/) |
| Mapas e localização | [react-native-maps](https://github.com/react-native-maps/react-native-maps) + [expo-location](https://docs.expo.dev/versions/latest/sdk/location/) |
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

## 🚀 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- [Node.js](https://nodejs.org/) (v18 ou superior recomendado)
- [npm](https://www.npmjs.com/) ou [yarn](https://yarnpkg.com/)
- [Expo CLI](https://docs.expo.dev/workflow/expo-cli/) (`npx expo --version`)
- Um dispositivo físico ou emulador Android / simulador iOS
- Conta no [Supabase](https://supabase.com)
- Chave da [Google Maps API](https://console.cloud.google.com/) (para mapas)

---

## 📦 Instalação e configuração

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/enlace-rede-adocao.git
cd enlace-rede-adocao
```

### 2. Instale as dependências

```bash
npm install
# ou
yarn install
```

### 3. Configure as variáveis de ambiente

Copie o arquivo de exemplo:

```bash
cp .env.example .env
```

Edite o `.env` com seus valores:

```env
EXPO_PUBLIC_SUPABASE_URL=https://seu-projeto.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=sua-chave-publica-anon
```

### 4. Configure o Supabase

Crie um projeto no [Supabase](https://supabase.com) e execute o script de inicialização no editor SQL:

```sql
-- supabase/init.sql
```

O script cria:
- Tabelas: `users`, `animals`, `animal_photos`, `animal_tombstones`, `favorites`, `adoption_interests`
- Triggers de `updated_at` e sincronização de tombstones
- Políticas de Row Level Security (RLS) em todas as tabelas
- Bucket de Storage `animal-photos` (5 MB, apenas WebP)

### 5. Configure a Google Maps API

No `app.json`, substitua o valor placeholder:

```json
"googleMapsApiKey": "SUA_CHAVE_GOOGLE_MAPS_AQUI"
```

Também adicione a chave ao seu projeto no [Google Cloud Console](https://console.cloud.google.com/) e ative as APIs:
- Maps SDK for Android
- Maps SDK for iOS
- Places API (opcional)

### 6. Rode o projeto

```bash
# Inicia o servidor de desenvolvimento
npm start

# Android
npm run android

# iOS (apenas macOS)
npm run ios

# Web
npm run web

# Tunelamento (útil para testar em dispositivos físicos fora da mesma rede)
npm run tunnel
```

---

## 🔐 Variáveis de ambiente

| Variável | Descrição | Exemplo |
|---|---|---|
| `EXPO_PUBLIC_SUPABASE_URL` | URL do projeto Supabase | `https://abc123.supabase.co` |
| `EXPO_PUBLIC_SUPABASE_ANON_KEY` | Chave pública anônima do Supabase | `eyJhbGciOiJIUzI1NiIs...` |

> ⚠️ Nunca commite o arquivo `.env` real. Use apenas o `.env.example` no versionamento.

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

## 🧱 Banco de dados e Supabase

O arquivo `supabase/init.sql` é idempotente e define:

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

- **RLS habilitado** em todas as tabelas públicas.
- Políticas granulares de select, insert, update e delete por dono/administrador.
- Bucket `animal-photos` com upload restrito ao dono da pasta (UID do usuário).

---

## 📴 Offline-first e sincronização

O Enlace adota uma abordagem **offline-first**:

1. **Leitura:** dados são lidos primeiro do SQLite local.
2. **Escrita:** alterações são salvas localmente e enfileiradas para sincronização.
3. **Sincronização:** o módulo `AutoSync` (`src/adapters/sync`) envia as alterações pendentes para o Supabase quando a conexão retorna (monitorado via `netinfo`).
4. **Tombstones:** exclusões e ocultações de anúncios são propagadas via tabela `animal_tombstones` para evitar dados órfãos nos dispositivos offline.

---

## 🗺️ Mapas e localização

- `react-native-maps` para exibição de animais no mapa.
- `expo-location` para obter a localização aproximada do usuário.
- Raio de busca padrão: até **10 km**.
- Permissões configuradas no `app.json` para iOS (`NSLocationWhenInUseUsageDescription`) e Android (`ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION`).
- A localização é usada para preencher bairro/cidade do anúncio e filtrar animais próximos.

---

## 📸 Mídia e permissões

| Recurso | Biblioteca | Permissão |
|---|---|---|
| Selecionar foto da galeria | expo-image-picker | `NSPhotoLibraryUsageDescription` / `READ_MEDIA_IMAGES` |
| Tirar foto com câmera | expo-camera | `NSCameraUsageDescription` / `CAMERA` |
| Compartilhar anúncio | expo-sharing | — |
| Gerar PDF do anúncio | expo-print | — |

As mensagens de permissão estão personalizadas no `app.json` e nos plugins do Expo.

---

## 🧪 Testes

O projeto usa **Jest** com `@testing-library/react-native`.

```bash
# Rodar todos os testes
npm test

# Verificar tipos TypeScript
npm run typecheck
```

Os testes ficam em `src/__tests__/`.

---

## 📜 Scripts disponíveis

| Script | Descrição |
|---|---|
| `npm start` | Inicia o servidor de desenvolvimento Expo |
| `npm run android` | Abre no Android |
| `npm run ios` | Abre no iOS (macOS) |
| `npm run web` | Abre no navegador |
| `npm run tunnel` | Inicia em modo túnel (offline, com limpeza de cache) |
| `npm test` | Executa os testes com Jest |
| `npm run typecheck` | Verifica tipos TypeScript (`tsc --noEmit`) |

---

## 🤝 Contribuição

Contribuições são bem-vindas! Para contribuir:

1. Faça um fork do repositório.
2. Crie uma branch para sua feature: `git checkout -b feature/minha-feature`
3. Commit suas mudanças: `git commit -m 'feat: adiciona minha feature'`
4. Push para a branch: `git push origin feature/minha-feature`
5. Abra um Pull Request.

Ao abrir um issue ou PR, descreva claramente:
- O problema ou proposta
- Passos para reproduzir (se for bug)
- Screenshots (se for UI)
- Qualquer alteração no banco de dados ou variáveis de ambiente

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

---

## 👥 Autores / Créditos

Desenvolvido como projeto da disciplina de **Desenvolvimento Mobile (DevMobile)**.

- Stack: Expo, React Native, TypeScript, Supabase
- Documentação adicional: pasta `docs/`

---

> 💡 Dica: se for usar este README em um repositório público, lembre-se de adicionar um arquivo `LICENSE` e substituir os placeholders de URLs e chaves pelos seus próprios valores antes de commitar.