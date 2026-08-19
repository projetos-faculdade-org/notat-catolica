# Notat — Como rodar o projeto

Documento de setup completo, testado em **macOS 26.5 (Apple Silicon / arm64)**.

O projeto é um app **Flutter** com backend **Firebase** (Auth + Firestore + Storage +
Messaging). Só existem as plataformas **Android** e **iOS** — as pastas `web/`, `macos/`,
`windows/` e `linux/` foram removidas do repositório, então o app **só roda em
emulador/simulador ou aparelho físico**.

---

## 1. Pré-requisitos (o que precisa estar instalado)

| Ferramenta | Versão exigida | Por quê |
|---|---|---|
| Flutter | **3.3.10** (nem a mais recente, nem a 3.7) | Ver o aviso abaixo — a versão é mais restrita do que o `pubspec.yaml` sugere. |
| JDK | **17** | O Gradle 7.4 + AGP 7.1.2 do projeto não funcionam com Java 21+. |
| Android SDK | API 33 + build-tools | Para build/emulador Android. |
| Xcode | 14+ (opcional) | Só se for rodar no iOS. Command Line Tools sozinho **não** basta. |
| Conta Firebase | — | Os arquivos de config são gitignored e não vêm no repo. |

### ⚠️ Por que exatamente o Flutter 3.3.10

O `pubspec.yaml` pede `sdk: ">=2.17.6 <3.0.0"`, o que sugere que qualquer Flutter até a série 3.7
serviria. **Não serve.** Testado na prática:

| Versão do Flutter | Resultado |
|---|---|
| 3.10+ (Dart 3) | `pub get` falha na hora — Dart 3 viola `<3.0.0` |
| **3.7.12** | `pub get` passa, mas a **compilação falha**: |
| | `flutter_quill-5.4.1/lib/src/widgets/raw_editor.dart:233: Error: The non-abstract class 'RawEditorState' is missing implementations for these members: TextInputClient.didChangeInputControl, TextInputClient.performSelector` |
| **3.3.10** | ✅ compila e roda |

O motivo: o Flutter 3.7 adicionou dois métodos obrigatórios à interface `TextInputClient`, e o
`flutter_quill 5.4.1` (o editor de texto do app) é anterior a isso. Como o `flutter_quill`
declara `flutter: ">=3.0.0"` **sem limite superior**, o `pub get` não tem como avisar — o erro só
aparece na compilação.

### ⚠️ Não deixe o `pubspec.lock` ser re-resolvido

O `pubspec.lock` versionado no repositório **é parte essencial do setup**, não um detalhe. Ele
fixa `animated_text_kit 4.2.2`, `math_keyboard 0.1.7` e `flutter_quill 5.4.1` — versões que
funcionam com o Flutter 3.3.

Se o lock for regenerado por uma versão diferente do Flutter (cada versão do Flutter fixa pacotes
internos diferentes e dispara uma re-resolução em cascata), o pub sobe esses pacotes para
`animated_text_kit 4.3.0` e `math_keyboard 0.1.9`, que usam APIs que não existem no Flutter 3.3, e
a build quebra com erros como `No named parameter with the name 'textScaler'`.

Se isso acontecer, restaure o arquivo:

```bash
git checkout -- pubspec.lock
flutter pub get     # com o Flutter 3.3.10 no PATH, ele respeita o lock e não altera nada
```

---


## 2. Instalar o Flutter 3.3.10

Não use `brew install flutter` — ele instala a versão mais recente, incompatível com este projeto.
Baixe o zip oficial da versão exata (macOS Apple Silicon):

```bash
mkdir -p ~/development
curl -fL -o /tmp/flutter3310.zip \
  "https://storage.googleapis.com/flutter_infra_release/releases/stable/macos/flutter_macos_arm64_3.3.10-stable.zip"
unzip -q /tmp/flutter3310.zip -d /tmp/f3310
mv /tmp/f3310/flutter ~/development/flutter-3.3.10

export PATH="$HOME/development/flutter-3.3.10/bin:$PATH"
flutter --version   # deve mostrar: Flutter 3.3.10 • Dart 2.18.6
```

Para deixar permanente, adicione ao `~/.zshrc`:

```bash
echo 'export PATH="$HOME/development/flutter-3.3.10/bin:$PATH"' >> ~/.zshrc
```

> Prefira o zip ao `git clone`: num clone raso o Flutter faz um `git fetch --tags` no primeiro
> comando, o que leva vários minutos e ainda deixa o SDK "on an unknown channel".

## 3. Instalar o JDK 17

O Gradle 7.4 / AGP 7.1.2 usados pelo projeto **não suportam Java 21+** (que é o que já
estava instalado nesta máquina). Instale o 17 lado a lado:

```bash
brew install openjdk@17
```

Ele fica em `/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home`.
Não precisa de `brew link` — basta apontar o Flutter para ele (passo 4).

## 4. Instalar o Android SDK

Não precisa do Android Studio completo — as command line tools bastam:

```bash
brew install --cask android-commandlinetools
```

O SDK fica em `/opt/homebrew/share/android-commandlinetools`. Aceite as licenças e instale os
pacotes (API 33, que é a `compileSdkVersion` do Flutter 3.7):

```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools

yes | sdkmanager --licenses
sdkmanager --install "platform-tools" "platforms;android-33" "build-tools;33.0.2" \
                     "emulator" "system-images;android-33;google_apis;arm64-v8a"
```

Aponte o Flutter para esse SDK:

```bash
flutter config --android-sdk /opt/homebrew/share/android-commandlinetools
```

### Variáveis de ambiente (coloque no `~/.zshrc`)

```bash
export PATH="$HOME/development/flutter/bin:$PATH"
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
export PATH="$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator:$PATH"
```

`JAVA_HOME` é o ponto crítico: sem ele o Gradle pega o Java 21 do sistema e a build falha.

## 5. Configurar o Firebase (obrigatório — o app não builda sem isso)

Os arquivos de configuração do Firebase estão no `.gitignore` (linhas 50-51) e **não vêm no
repositório**. Além disso, `android/app/build.gradle:27` aplica o plugin
`com.google.gms.google-services`, que **falha a build** se o `google-services.json` não existir.
Ou seja: sem um projeto Firebase próprio, o app nem compila.

### 5.1. Criar o projeto

1. Acesse <https://console.firebase.google.com/> e crie um projeto (pode desativar o Analytics).

### 5.2. Registrar o app Android

1. No projeto, adicione um app **Android** com o package name:
   ```
   com.example.flutter_application_again
   ```
   (é o valor de `android/app/build.gradle` → `applicationId` e do `AndroidManifest.xml` → `package`)
2. Baixe o `google-services.json` e coloque em:
   ```
   android/app/google-services.json
   ```

### 5.3. Registrar o app iOS (só se for rodar no iOS)

1. Adicione um app **iOS** com o bundle id:
   ```
   com.example.flutterApplicationAgain
   ```
2. Baixe o `GoogleService-Info.plist` e adicione **pelo Xcode** (arrastar para dentro do target
   `Runner`, marcando "Copy items if needed"). Copiar pelo Finder não basta — o arquivo precisa
   estar registrado no target.

### 5.4. Habilitar os serviços usados

| Serviço | Necessário? | Onde é usado |
|---|---|---|
| **Authentication → Email/Senha** | **Sim** | `lib/resources/auth_methods.dart` |
| **Cloud Firestore** | **Sim** | `lib/resources/firestore_methods.dart`, providers |
| Storage | Não | dependência declarada, mas sem uso no código |
| Messaging | Não | dependência declarada, mas sem uso no código |

No Authentication, habilite o provedor **E-mail/senha**. O app exige **verificação de e-mail**:
depois do cadastro ele trava em `verify_email_screen` até você clicar no link enviado
(`lib/screens/wrapper.dart:20`).

### 5.5. Regras do Firestore

Atenção ao formato dos dados: o app usa o **UID do usuário como nome da coleção raiz**
(`FirebaseFirestore.instance.collection(AuthService().useUid)`), com um documento por nota mais
um documento fixo `folders`. As regras precisam refletir isso:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

Se criar o banco em "modo de teste", ele funciona por 30 dias e depois bloqueia tudo — prefira
já colar as regras acima.

## 6. Rodar o app

### Android (emulador)

Criar o emulador uma única vez:

```bash
avdmanager create avd -n notat -k "system-images;android-33;google_apis;arm64-v8a"
```

> Não use a flag `-d pixel_6`: nesta instalação ela falha com
> `Could not load devices from .../devices.xml`, porque as command line tools não trazem o
> catálogo de perfis de aparelho. Sem a flag, o AVD é criado com o perfil padrão e funciona.

Subir o emulador e rodar:

```bash
emulator -avd notat &        # abre a janela do emulador
adb wait-for-device          # espera o boot
flutter devices              # confirma que o emulador apareceu
flutter pub get
flutter run
```

> ⚠️ **Atenção ao `flutter devices`.** Antes de subir o emulador ele lista
> `macOS (desktop)` como dispositivo disponível. **Não dá para rodar o app ali** — a pasta
> `macos/` foi removida do repositório. Se você der `flutter run` sem emulador, o Flutter tenta
> o macOS e falha. Confirme que o `emulator-5554` aparece na lista antes de rodar.

### iOS (simulador)

Requer **Xcode completo** (a App Store, ~15 GB) — as Command Line Tools sozinhas não buildam
app iOS. Depois de instalar:

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -runFirstLaunch
brew install cocoapods
open -a Simulator
flutter run
```

### Sobre o `gradlew` ausente

O repositório **não contém** `android/gradlew` nem `android/gradle/wrapper/gradle-wrapper.jar` —
os dois estão no `android/.gitignore` (linhas 1 e 4). Isso é o padrão do Flutter e **não é um
problema**: o próprio `flutter run`/`flutter build` injeta o wrapper a partir do cache do SDK no
primeiro build.

A consequência prática é que **antes do primeiro build** qualquer comando `cd android && ./gradlew ...`
falha com `no such file or directory: ./gradlew`. Rode um `flutter build apk --debug` primeiro.

### Verificar o ambiente

```bash
flutter doctor
```

Resultado esperado depois de seguir os passos acima (Android pronto, iOS pendente):

```
[✓] Flutter (Channel stable, 3.3.10, on macOS 26.5.2)
[✓] Android toolchain - develop for Android devices (Android SDK version 33.0.2)
[✗] Xcode - develop for iOS and macOS         <- só importa se for rodar no iOS
[✗] Chrome - develop for the web              <- irrelevante: o projeto não tem pasta web/
[!] Android Studio (not installed)            <- irrelevante: usamos as command line tools
[✓] VS Code
[✓] Connected device
[✓] HTTP Host Availability
```

Os itens marcados como irrelevantes acima **não impedem** o app de rodar no Android.

## 7. Problemas conhecidos do repositório (já corrigidos ou a corrigir)

### Corrigido durante este setup

**`applicationId` vazio** — `android/app/build.gradle:48` tinha `applicationId ""`, o que faz a
build Android falhar. Foi preenchido com `com.example.flutter_application_again` (mesmo package
do `AndroidManifest.xml`). **Esse valor precisa ser exatamente o mesmo registrado no Firebase.**

### Ainda em aberto (não bloqueiam a execução)

**`flutter_lints` nunca foi aplicado.** No `pubspec.yaml` a linha `flutter_lints: ^2.0.0` está
indentada **dentro** do bloco `flutter_icons:`, então não é uma dev_dependency de verdade. Por
isso o `flutter analyze` reclama:
`The include file 'package:flutter_lints/flutter.yaml' ... can't be found`.
Correção: mover a linha para dentro de `dev_dependencies:`, sem indentação extra.

**`flutter test` falha.** O único teste (`test/widget_test.dart`) é o template padrão do
"counter app" — testa um contador que não existe neste projeto. Precisa ser reescrito ou removido.

**Warnings do analyze** (4, nenhum bloqueante):
- `signup_screen.dart:102` — variável local `size` não usada
- `verify_email_screen.dart:69` — `dispose` declarado mas não referenciado
- `folder_menu.dart:7` — `FolderMenu.selected` não é `final` numa classe `@immutable`

**`device_preview` fica ativo em debug.** `lib/main.dart:21` envolve o app no `DevicePreview`
sempre que não for release, então em `flutter run` a tela aparece dentro de um mockup de celular
com barra de ferramentas. É comportamento esperado, não bug. Para desligar, troque
`enabled: !kReleaseMode` por `enabled: false`.

**`pubspec.lock` tem um diff residual pequeno** (12 linhas) depois do `pub get` com o Flutter
3.3.10: `async 2.8.2 → 2.9.0`, `characters 1.2.0 → 1.2.1` e a remoção de `charcode`. São pacotes
**fixados pela própria versão do Flutter**, não escolhas do projeto — o lock original foi gerado
com um Flutter 3.x um pouco diferente. É inofensivo e a build funciona com ele. Pode commitar ou
descartar; se descartar, o próximo `pub get` recria o mesmo diff.

Isso é diferente do problema descrito na seção 1: lá o lock era **re-resolvido inteiro** e subia
`animated_text_kit`/`math_keyboard` para versões que quebram a build. Se o diff do lock for grande
e tocar esses pacotes, algo está errado — restaure com `git checkout -- pubspec.lock`.

## 8. Onde fica o backend e quanto custa

### Não existe backend próprio

Não há nenhum código de servidor neste repositório — `lib/` é o app inteiro. O backend é o
**Firebase**, hospedado pelo Google. O app fala **direto do celular** com os servidores do Google
pelos SDKs (`cloud_firestore`, `firebase_auth`); não há uma API intermediária escrita por nós.

É o mesmo papel que o Supabase cumpre, com três diferenças práticas:

| | Firebase (este projeto) | Supabase |
|---|---|---|
| Hospedagem | Só na nuvem do Google | Nuvem ou self-hosted |
| Banco | Firestore (NoSQL, documentos) | Postgres (relacional) |
| Autorização | Firestore Security Rules | RLS do Postgres |

Como não existe servidor no meio, **quem protege os dados são as Security Rules** (seção 5.5) —
não há validação server-side. Qualquer regra de negócio hoje mora no cliente.

### Plano gratuito é suficiente

O projeto roda inteiro no plano **Spark (gratuito)**, sem cartão de crédito.

| Serviço | Uso no app | Custo |
|---|---|---|
| Authentication (e-mail/senha) | sim | gratuito e ilimitado |
| Cloud Firestore | sim | dentro da cota gratuita |
| Cloud Storage | **não usado** (só declarado no pubspec) | — |
| Cloud Messaging | **não usado** (só declarado no pubspec) | gratuito |

Cotas diárias gratuitas do Firestore: **50.000 leituras**, **20.000 escritas**, **20.000
exclusões**, 1 GiB armazenado e 10 GiB/mês de tráfego.

⚠️ **Não habilite o Cloud Storage.** Ele não é usado por nenhuma linha do código, e desde 2024 o
Storage exige o plano **Blaze (pago, com cartão)** em projetos novos. Habilitar "por via das
dúvidas" te obriga a cadastrar cartão à toa.

### O que consome cota aqui

- `notesProvider` e `folderProvider` (`lib/providers/`) são streams `.snapshots()` sobre a coleção
  inteira do usuário — cada documento entregue conta como uma leitura.
- `clearAllNotes` / `deleteAllDocs` (`lib/resources/firestore_methods.dart:85,128`) fazem
  `collection(uid).get()`, ou seja, leem a coleção inteira antes de apagar.

Na prática: com ~30 notas por usuário, 50.000 leituras/dia dão conta de mais de mil aberturas do
app por dia. Para um projeto de faculdade não chega perto do limite.

### Quando passaria a custar (plano Blaze)

Cloud Functions, Cloud Storage, autenticação por SMS, domínio customizado no Hosting, ou estourar
as cotas diárias acima. Vale saber que o Blaze **não tem teto de gasto rígido** — só alertas de
orçamento.

## 9. Resumo executável (sequência verificada de ponta a ponta)

Com tudo já instalado, a partir de um terminal novo:

```bash
# 1. ambiente
export PATH="$HOME/development/flutter-3.3.10/bin:$PATH"
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
export PATH="$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator:$PATH"

# 2. emulador
emulator -avd notat &
adb wait-for-device

# 3. app
cd ~/Documents/Dev/Faculdade/notat-catolica
flutter pub get
flutter run              # ou: flutter build apk --debug
```

### Resultado confirmado nesta máquina

```
✓  Built build/app/outputs/flutter-apk/app-debug.apk
I FirebaseApp: Device unlocked: initializing all Firebase APIs for app [DEFAULT]
I FirebaseInitProvider: FirebaseApp initialization successful
I ActivityTaskManager: Fully drawn com.example.flutter_application_again/.MainActivity
```

O app abre na tela de introdução do Notat, com os botões **Sign up** e **Login**, dentro do
mockup do `DevicePreview`. O Firebase inicializa sem erro.

**Fluxo completo testado no emulador, ponta a ponta:**

| Etapa | Resultado |
|---|---|
| Criar conta (Authentication) | ✅ usuário criado |
| Gravação inicial do documento `folders` no Firestore | ✅ sem `PERMISSION_DENIED` |
| Login com e-mail e senha | ✅ autenticado |
| Chegar na HomePage | ✅ (com `kBypassEmailVerification = true`) |
| Abrir o editor Quill e escrever uma nota | ✅ barra de formatação funcional |
| Salvar a nota no Firestore | ✅ gravada |
| Nota aparecer na lista via stream em tempo real | ✅ card renderizado na aba "All" |

Conta usada no teste: `teste.notat@example.com` / `Teste@1234`.

### Tempos de referência (primeira vez, nesta máquina)

| Etapa | Tempo |
|---|---|
| Download do Flutter 3.3.10 (≈1 GB) | ~3 min |
| Download do Android SDK + imagem do emulador (≈9,6 GB) | ~10 min |
| Primeiro `flutter build apk --debug` (baixa Gradle 7.4 e dependências) | ~6 min |
| Builds seguintes | ~1-2 min |

## 10. Erros de execução já observados

### `PERMISSION_DENIED` ao criar conta

```
W Firestore: [Firestore]: Write failed at <uid>/folders:
  Status{code=PERMISSION_DENIED, description=Missing or insufficient permissions.}
```

**Causa:** o banco Firestore existe, mas as regras ainda são as padrão do modo produção
(`allow read, write: if false`). Publique as regras da seção 5.5.

**O que torna esse erro perigoso:** ele é **silencioso na interface**. O fluxo é:

1. `AuthService.createUser()` cria a conta no Authentication — **isso funciona**
2. em seguida chama `FirestoreFolderService.createMainFolder()`, que tenta gravar o documento
   `folders`
3. essa gravação é negada, mas `createMainFolder()` apenas devolve a mensagem de erro — e o
   `createUser()` **ignora o retorno** (`lib/resources/auth_methods.dart:16`)
4. o app exibe **"Account created successfully"** e volta para a tela de introdução

Resultado: a conta existe no Authentication, mas **o documento `folders` dela nunca foi criado**.
Como esse documento é a raiz da estrutura de pastas, contas criadas nesse estado ficam
inconsistentes mesmo depois de as regras serem corrigidas.

**Se isso acontecer:** publique as regras e **apague o usuário de teste** em
Authentication → Users, para recriá-lo do zero.

### Depois do cadastro o app volta para a tela de introdução

É o comportamento projetado, não um bug de setup. `signup_screen.dart:185` faz
`Navigator.pop()` após o cadastro, e o `Wrapper` (`lib/screens/wrapper.dart:20`) só libera a
`HomePage` para usuários com **e-mail verificado**. Sem verificar o e-mail, o app volta para a
introdução. Entre por **Login** para chegar à tela de verificação.

### Use um e-mail real para testar

O app **exige verificação de e-mail** para liberar a `HomePage` — tanto o `Wrapper`
(`lib/screens/wrapper.dart:20`) quanto o login (`lib/screens/authentication/login_screen.dart:84`)
checam `emailVerified`. Sem clicar no link enviado, o login para no bottom sheet "Verify Email".

Ou seja: **não adianta cadastrar com um e-mail fictício** (`@example.com` e afins). Use um
endereço real que você consiga abrir — um alias serve (`seunome+notat@gmail.com`).

O console do Firebase **não** tem um botão para marcar um usuário como verificado; a única forma
programática é o Admin SDK (`admin.auth().updateUser(uid, {emailVerified: true})`), que exige
baixar uma chave de service account.

#### Desligando a exigência para desenvolvimento

As duas checagens (`wrapper.dart:20` e `login_screen.dart:84`) passam pelo mesmo getter, então dá
para desligar tudo num ponto só. Em `lib/resources/auth_methods.dart`:

```dart
/// TEMPORÁRIO (setup/desenvolvimento): quando `true`, o app deixa de exigir
/// verificação de e-mail para liberar a HomePage.
/// Volte para `false` antes de qualquer build de produção.
static const bool kBypassEmailVerification = true;

bool get isVerified =>
    kBypassEmailVerification || _auth.currentUser!.emailVerified;
```

**Este repositório está com a flag em `true`** para permitir testar o app sem uma caixa de entrada
real. Para restaurar o comportamento original, troque para `false` e recompile — não há nenhuma
outra alteração a desfazer.

⚠️ Com a flag ligada, qualquer conta entra no app sem confirmar o e-mail. Isso é aceitável em
desenvolvimento, mas em produção remove a única barreira contra cadastros com e-mails de terceiros
ou inexistentes.

Mudança em código Dart exige recompilar (`flutter run` ou `flutter build apk --debug`) — não basta
reabrir o app.

