# Notat — Como o projeto está estruturado

Documento para quem **não conhece Flutter nem Firebase**. Explica o que existe em cada pasta,
como os dados são guardados e como cada fluxo do app funciona.

---

## 1. Existe código de backend neste repositório?

**Não existe servidor.** Não há nenhuma pasta de API, nenhum endpoint, nenhum banco rodando na
sua máquina. O app instalado no celular conversa **direto** com os servidores do Google.

Mas existe algo que faz o *papel* de backend dentro do app: a pasta **`lib/resources/`**. Num
projeto com servidor, essas funções estariam numa API; aqui elas rodam dentro do celular do
usuário e falam com o Firestore pelo SDK.

O que **não** está versionado neste repositório e vive só no console do Firebase:

- as **Security Rules** (o que cada usuário pode ler/escrever)
- a configuração do projeto (`google-services.json`, que é gitignored)
- quais provedores de login estão habilitados

> Isso é uma fragilidade: as regras de segurança são a única proteção dos dados e não estão no
> Git. O ideal seria ter um `firestore.rules` versionado aqui.

---

## 2. Os cinco conceitos de Flutter que bastam para ler este código

1. **Dart** é a linguagem. **Tudo na tela é um "widget"** — texto, botão, espaçamento, a tela
   inteira. Widgets são aninhados uns dentro dos outros formando uma árvore.
2. Todo widget tem um método **`build()`** que devolve a árvore visual. Quando o estado muda, o
   Flutter chama `build()` de novo e redesenha.
3. **`StatelessWidget`** = não muda sozinho. **`StatefulWidget`** = guarda estado interno e pode
   se redesenhar (`setState`).
4. **`pubspec.yaml`** é o `package.json` do projeto: dependências, assets, versão.
5. **`lib/main.dart`** é o ponto de entrada — a função `main()`.

Além disso, este projeto usa **Riverpod** para gerenciamento de estado. A ideia: em vez de a tela
buscar dados, ela **observa** um "provider". Quando o dado muda, quem observa se redesenha
sozinho. Aqui os providers são `StreamProvider`, ou seja, ligados a um fluxo contínuo de dados
vindo do Firestore.

---

## 3. Os quatro conceitos de Firebase que bastam

1. **Firebase é um "backend como serviço"** (BaaS): você não escreve servidor, usa os serviços
   prontos do Google.
2. **Authentication** cuida de conta/senha/sessão. Cada usuário ganha um **UID** (string única).
3. **Firestore** é o banco. É **NoSQL**, organizado assim:
   `coleção` → `documento` → `campos`. Não tem tabela, nem schema fixo, nem JOIN.
4. **`.snapshots()`** é o superpoder: em vez de "buscar uma vez", você **assina** um documento ou
   coleção e recebe atualizações em **tempo real** sempre que algo muda no servidor.

---

## 4. Mapa da raiz do projeto

| Pasta/arquivo | O que é |
|---|---|
| **`lib/`** | Todo o código Dart do app. É aqui que se trabalha. |
| `android/` | Projeto nativo Android (Gradle). Onde entra o `google-services.json` e onde ficam `applicationId`, permissões, ícone. |
| `ios/` | Projeto nativo iOS (Xcode). Onde entra o `GoogleService-Info.plist`. |
| `assets/` | Imagens e animações (`logo.png`, o fundo das telas de login, a animação Lottie do astronauta). Precisam estar declaradas no `pubspec.yaml` para existirem em runtime. |
| `test/` | Testes. Só tem o template padrão, que **não corresponde a este app**. |
| `pubspec.yaml` | Dependências, assets, versão. |
| `pubspec.lock` | Versões exatas resolvidas (equivalente ao `package-lock.json`). |
| `analysis_options.yaml` | Configuração do analisador estático / lints. |
| `.metadata` | Arquivo interno do Flutter (qual versão criou o projeto). Não se mexe. |

As pastas `android/` e `ios/` são geradas pelo Flutter e quase nunca editadas à mão — as exceções
são exatamente as coisas de configuração acima.

---

## 5. Dentro de `lib/` — camada por camada

```
lib/
├── main.dart          ← ponto de entrada
├── models/            ← formato dos dados
├── resources/         ← "o backend do app": tudo que fala com o Firebase
├── providers/         ← ponte reativa entre Firestore e telas (Riverpod)
├── screens/           ← telas inteiras
├── widgets/           ← pedaços de tela reutilizáveis
└── utils/             ← tema de cores e regex de validação
```

### `main.dart`
Inicializa o Firebase (`Firebase.initializeApp()`), envolve o app no `ProviderScope` (exigido pelo
Riverpod) e no `DevicePreview`, define o tema escuro e as rotas nomeadas, e aponta a tela inicial
para o `Wrapper`.

### `models/note.dart`
Define o que é uma nota. Campos:

| Campo | Conteúdo |
|---|---|
| `document` | O conteúdo rico da nota, como **JSON do formato Delta** (formato do editor Quill) |
| `searchableDocument` | O mesmo texto, mas em texto puro e minúsculo — feito para busca |
| `title` | Título (vira `'untitled'` se vazio) |
| `folder` | Nome da pasta a que pertence |
| `date` | Data/hora, usada para ordenar |
| `uid` | Identificador único da nota (UUID v4) |

Repare: existe `toJson()` (para gravar) mas **não existe `fromJson()`** — na leitura o código
acessa o `Map` cru (`data['document']`), sem tipagem.

### `resources/` — a camada que fala com o Firebase

| Arquivo | Classe | Responsabilidade |
|---|---|---|
| `auth_methods.dart` | `AuthService` | criar conta, login, reset de senha, logout, apagar conta, e o getter `useUid` (UID do usuário logado) |
| `firestore_methods.dart` | `FirestoreService` | CRUD das notas |
| `firstore_folder_methods.dart` *(typo no nome do arquivo)* | `FirestoreFolderService` | criar/apagar pastas e manter a lista de notas de cada pasta |
| `internet_connection.dart` | `Connection` | checa se há internet antes de gravar |

### `providers/` — a ponte reativa

Dois `StreamProvider` de uma linha cada, que assinam o Firestore e entregam atualizações em tempo
real para a UI:

- `notesProvider` → todas as notas do usuário, ordenadas por data decrescente
- `folderProvider` → o documento `folders`

### `screens/` e `widgets/`

- `screens/wrapper.dart` — decide qual tela mostrar conforme o estado de login
- `screens/authentication/` — introdução, login, cadastro, verificação de e-mail, esqueci a senha
- `screens/functionalities/` — home, criar nota, editar nota
- `screens/errorAndLoading/` — telas de carregando, erro e "nada aqui"
- `widgets/notesRelated/` — a aba de notas, os cards, o cabeçalho, a lista dentro de uma pasta
- `widgets/foldersRelated/` — a aba de pastas, o diálogo de criar pasta, o menu de contexto
- `widgets/reusedComponents/` — campo de texto, botão, snackbar, animação de transição
- `utils/colors.dart` — o tema escuro inteiro; `utils/regex.dart` — validação de e-mail e senha

---

## 6. Como os dados ficam guardados no Firestore

Este é o ponto mais importante — e o mais incomum — do projeto:

```
raiz do banco
└── "aBc123XyZ..."              ← COLEÇÃO cujo nome é o UID do usuário
    ├── documento "folders"     ← documento especial, um mapa pasta → lista de notas
    │      { "All": ["uuid-1", "uuid-2"], "Faculdade": ["uuid-2"] }
    │
    ├── documento "uuid-1"      ← uma nota
    │      { title, document, searchableDocument, folder, date, uid }
    └── documento "uuid-2"      ← outra nota
```

Duas consequências que não são óbvias:

**1. O documento `folders` mora na mesma coleção das notas.** Por que ele não aparece na lista de
notas? Porque `notesProvider` faz `.orderBy('date')`, e o Firestore **exclui automaticamente
documentos que não têm o campo usado no `orderBy`**. Como `folders` não tem `date`, ele some da
lista. Funciona, mas é acidental e frágil: no dia em que alguém remover o `orderBy`, o documento
de pastas vai aparecer como se fosse uma nota.

**2. A pasta de uma nota é guardada em dois lugares.** No campo `folder` dentro da nota **e** no
array dentro do documento `folders`. Os dois precisam ser mantidos em sincronia na mão — é o que
`updateFolder()` faz ao mover uma nota (remove o uid do array antigo, adiciona no novo). Se uma
das duas escritas falhar, os dados ficam inconsistentes.

---

## 7. Os fluxos principais, passo a passo

### Abrir o app
1. `main()` inicializa o Firebase.
2. `Wrapper` assina `FirebaseAuth.instance.userChanges()` — um stream que emite sempre que o
   estado de login muda.
3. Sem usuário → `IntroductionScreen` (com botões de login/cadastro).
   Com usuário **e e-mail verificado** → `HomePage`.

### Criar conta
1. `AuthService.createUser()` cria a conta no Firebase Authentication.
2. Em seguida chama `createMainFolder()`, que grava o documento `folders` com `{ "All": [] }`.
   É esse passo que "inicializa" o banco do usuário.
3. A tela `verify_email_screen` dispara o e-mail de verificação e fica **recarregando o usuário
   periodicamente** até detectar que foi verificado. Enquanto isso o app não libera a home.

### Criar uma nota
1. `create_note.dart` mostra o editor **flutter_quill**.
2. Ao salvar, converte o conteúdo em duas formas: `jsonEncode(delta)` → campo `document`, e o
   texto puro → campo `searchableDocument`.
3. `FirestoreService.addDocument()` gera um UUID, **checa a internet**, grava o documento e chama
   `addDocToFolder()` para inserir o UUID no array da pasta.

### Listar notas
`notesProvider` (stream) → `NotesTab` → `NoteCards`. Cada card renderiza um `QuillEditor` em modo
somente-leitura em miniatura, ou seja, a prévia do card é o editor de verdade desenhado pequeno.

### Pastas
`folderProvider` assina o documento `folders`; `FoldersTab` desenha um grid com as chaves do mapa;
abrir uma pasta leva a `notes_inside_folder`, que filtra as notas daquela pasta.

### Apagar
- `deleteNote()` apaga o documento e remove o uid do array da pasta.
- `clearAllNotes()` lê a coleção inteira e apaga tudo **exceto** o documento `folders`.
- `deleteAccount()` apaga todos os documentos e depois a conta no Authentication.

---

## 8. Pontos frágeis da estrutura atual

Nada aqui impede o app de rodar — mas vale conhecer antes de mexer:

1. **UID como nome de coleção raiz.** O padrão do Firestore seria `users/{uid}/notes/{noteId}`.
   Do jeito atual, a raiz do banco ganha uma coleção nova por usuário, e fica impossível fazer
   consultas entre usuários (`collectionGroup`) ou escrever regras genéricas.
2. **O documento `folders` escondido pelo `orderBy`** (explicado na seção 6).
3. **Pasta duplicada** em dois lugares, sincronizada na mão, sem transação.
4. **O app desliga o modo offline de propósito.** O Firestore tem cache offline nativo, mas
   `Connection.checkInternet()` bloqueia a escrita quando não há internet e devolve
   `'No internet connection'`. O README atribui isso a um bug do FlutterFlow.
5. **A busca nunca foi implementada.** O campo `searchableDocument` é gravado em toda nota, mas
   nenhuma linha do app lê ou consulta esse campo.
6. **Toda regra de negócio está no cliente.** Sem servidor, a única barreira real são as Security
   Rules.
7. **Nomes legados:** o pacote se chama `flutter_application_again` e o arquivo de pastas tem um
   typo (`firstore_folder_methods.dart`).
