# TodoList

Aplicativo Android de lista de tarefas (*To-do list*), desenvolvido em Kotlin com Jetpack Compose. O projeto permite visualizar tarefas, criar novas tarefas, editar tarefas existentes, marcar tarefas como concluídas e excluí-las. Os dados são armazenados localmente com Room.

## Funcionalidades

- Listagem de tarefas cadastradas.
- Criação de tarefas com título e descrição opcional.
- Edição de tarefas existentes.
- Marcação de tarefas como concluídas ou pendentes.
- Exclusão de tarefas.
- Validação para impedir o salvamento sem título.
- Persistência local dos dados usando Room.
- Navegação entre a tela de listagem e a tela de criação/edição.

## Tecnologias e bibliotecas

- **Kotlin** — linguagem principal.
- **Android SDK** — plataforma de desenvolvimento.
- **Jetpack Compose** — construção da interface declarativa.
- **Material 3** — componentes e tema visual.
- **Room** — persistência local do banco de dados.
- **KSP** — processamento de código do Room.
- **Navigation Compose** — navegação entre telas.
- **ViewModel e Kotlin Coroutines/Flow** — gerenciamento de estado e operações assíncronas.
- **Kotlin Serialization** — suporte às rotas tipadas de navegação.
- **Gradle Kotlin DSL** — configuração do projeto e dependências.

## Estrutura do projeto

```text
TodoList/
├── app/
│   ├── src/
│   │   ├── androidTest/
│   │   │   └── java/com/rocketseat/todolist/
│   │   │       └── ExampleInstrumentedTest.kt
│   │   ├── main/
│   │   │   ├── java/com/rocketseat/todolist/
│   │   │   │   ├── data/
│   │   │   │   │   ├── TodoDao.kt
│   │   │   │   │   ├── TodoDatabase.kt
│   │   │   │   │   ├── TodoEntity.kt
│   │   │   │   │   ├── TodoRepository.kt
│   │   │   │   │   └── TodoRepositoryImpl.kt
│   │   │   │   ├── domain/
│   │   │   │   │   └── Todo.kt
│   │   │   │   ├── navigation/
│   │   │   │   │   └── TodoNavHost.kt
│   │   │   │   ├── ui/
│   │   │   │   │   ├── components/
│   │   │   │   │   │   └── TodoItem.kt
│   │   │   │   │   ├── feature/
│   │   │   │   │   │   ├── addedit/
│   │   │   │   │   │   ├── AddEditEvent.kt
│   │   │   │   │   │   ├── AddEditScreen.kt
│   │   │   │   │   │   └── AddEditViewModel.kt
│   │   │   │   │   │   └── list/
│   │   │   │   │   │       ├── ListEvent.kt
│   │   │   │   │   │       ├── ListScreen.kt
│   │   │   │   │   │       └── ListViewModel.kt
│   │   │   │   │   ├── theme/
│   │   │   │   │   │   ├── Color.kt
│   │   │   │   │   │   ├── Theme.kt
│   │   │   │   │   │   └── Type.kt
│   │   │   │   │   └── UiEvent.kt
│   │   │   │   └── MainActivity.kt
│   │   │   ├── res/
│   │   │   │   ├── drawable/
│   │   │   │   ├── mipmap-*/
│   │   │   │   ├── values/
│   │   │   │   └── xml/
│   │   │   ├── keepRules/
│   │   │   └── AndroidManifest.xml
│   │   └── test/
│   │       └── java/com/rocketseat/todolist/
│   │           └── ExampleUnitTest.kt
│   └── build.gradle.kts
├── gradle/
│   ├── libs.versions.toml
│   ├── gradle-daemon-jvm.properties
│   └── wrapper/
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
└── settings.gradle.kts
```

## Organização do código

- **data/**: contém a entidade `TodoEntity`, o DAO, a configuração do banco Room e a implementação do repositório.
- **domain/**: contém o modelo `Todo` usado pela aplicação.
- **navigation/**: define as rotas e o host de navegação do aplicativo.
- **ui/components/**: componentes reutilizáveis da interface, como o item de tarefa.
- **ui/feature/list/**: tela de listagem, eventos e ViewModel das tarefas.
- **ui/feature/addedit/**: tela e lógica de criação e edição de tarefas.
- **ui/theme/**: cores, tipografia e tema do aplicativo.

## Configurações identificadas

| Configuração | Valor |
|---|---|
| Nome do projeto | TodoList |
| Namespace | `com.rocketseat.todolist` |
| Application ID | `com.rocketseat.todolist` |
| Versão do app | `1.0` (versionCode `1`) |
| compileSdk | `37` |
| targetSdk | `37` |
| minSdk | `26` |
| Compatibilidade de código Java | Java 11 |
| Kotlin | `2.1.10` |
| Android Gradle Plugin | `9.3.3` |
| Room | `2.8.5` |
| Navigation Compose | `2.8.0` |

As versões acima foram lidas dos arquivos de configuração incluídos no projeto e podem mudar conforme futuras atualizações.

## Como abrir e executar

1. Extraia o arquivo do projeto, caso ainda esteja compactado.
2. Abra o Android Studio.
3. Selecione **Open** e escolha a pasta `TodoList`, onde está o arquivo `settings.gradle.kts`.
4. Aguarde a sincronização do Gradle e o download das dependências.
5. Conecte um dispositivo Android ou inicie um emulador compatível com `minSdk 26` ou superior.
6. Selecione a configuração `app` e pressione **Run**.

Também é possível compilar pelo terminal na pasta raiz do projeto:

```bash
# Windows
.\gradlew.bat assembleDebug

# Linux ou macOS
./gradlew assembleDebug
```

## Armazenamento de dados

O aplicativo utiliza o Room para armazenar as tarefas em um banco de dados local chamado `todo-app`. A tabela `todos` possui os campos:

- `id`: identificador numérico gerado automaticamente.
- `title`: título da tarefa.
- `description`: descrição opcional.
- `isCompleted`: indica se a tarefa foi concluída.

## Testes

O projeto contém diretórios de testes locais (`test`) e instrumentados (`androidTest`), com arquivos de exemplo gerados para testes. A presença desses arquivos não significa que exista uma suíte completa de testes funcionais.

## Estado do projeto

Este README descreve a estrutura e os recursos encontrados no código-fonte do arquivo fornecido. Recursos não identificados no código não são considerados implementados nesta documentação.
