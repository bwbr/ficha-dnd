# ficha-dnd

App mostrando como ter uma ficha com slots equipaveis

## Gerenciamento de Versão do Flutter com FVM

Este projeto utiliza o Flutter Version Management (FVM) para gerenciar a versão do Flutter por projeto, garantindo consistência entre diferentes ambientes de desenvolvimento.

### Instalação do FVM

#### Via Dart Pub (Recomendado)
```bash
dart pub global activate fvm
```

#### Via Homebrew (macOS/Linux)
```bash
brew tap leoafarias/fvm
brew install fvm
```

#### Via Chocolatey (Windows)
```bash
choco install fvm
```

Para mais informações sobre instalação, visite: https://fvm.app/documentation/getting-started/installation

### Configuração do FVM no Projeto

1. **Instalar uma versão específica do Flutter:**
   ```bash
   fvm install 3.35.0
   ```

2. **Definir a versão do Flutter para este projeto:**
   ```bash
   fvm use 3.35.0
   ```

   Isso criará um arquivo `.fvm/fvm_config.json` na raiz do projeto e um link simbólico `.fvm/flutter_sdk`.

3. **Instalar a versão global (opcional):**
   ```bash
   fvm global 3.35.0
   ```

### Uso do FVM

Após configurar o FVM, você pode usar os comandos Flutter com o prefixo `fvm`:

```bash
# Ao invés de 'flutter run'
fvm flutter run

# Ao invés de 'flutter pub get'
fvm flutter pub get

# Ao invés de 'flutter build'
fvm flutter build apk
```

### Configuração do Editor

#### VS Code
Instale a extensão [FVM](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter) e adicione ao `.vscode/settings.json`:

```json
{
  "dart.flutterSdkPath": ".fvm/flutter_sdk",
  "search.exclude": {
    "**/.fvm": true
  },
  "files.watcherExclude": {
    "**/.fvm": true
  }
}
```

#### Android Studio / IntelliJ
Vá em: `Languages & Frameworks > Flutter` e defina o Flutter SDK path para:
```
/caminho/do/projeto/.fvm/flutter_sdk
```

### Verificar Versão Atual

```bash
fvm flutter --version
```

### .gitignore

O FVM automaticamente adiciona `.fvm/flutter_sdk` ao `.gitignore`, mas mantém `.fvm/fvm_config.json` versionado para que todos os desenvolvedores usem a mesma versão do Flutter.

## Execução do Projeto

Todos os comandos Flutter devem ser executados a partir do diretório `/home/user/ficha-dnd/app`.

### Com FVM (Recomendado)
```bash
cd /home/user/ficha-dnd/app
fvm flutter pub get
fvm flutter run
```

### Sem FVM
```bash
cd /home/user/ficha-dnd/app
flutter pub get
flutter run
```

## Mais Informações

- Documentação oficial do FVM: https://fvm.app/
- Comandos disponíveis: https://fvm.app/documentation/guides/commands
