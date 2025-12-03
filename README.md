# Scanner Barcode - Aplicativo Móvel

Este documento serve como um guia abrangente para o aplicativo móvel **Scanner Barcode**, um projeto Android desenvolvido para a leitura eficiente e o processamento de códigos de barras. O aplicativo foi projetado para ser uma ferramenta robusta, integrando funcionalidades essenciais como autenticação de usuário, rastreamento de localização e comunicação de dados com um sistema de backend.

## 🌟 Funcionalidades Principais

O aplicativo oferece um conjunto de recursos focados em usabilidade e integração de dados:

| Funcionalidade | Descrição | Componentes Envolvidos |
| :--- | :--- | :--- |
| **Leitura de Código de Barras** | Funcionalidade central para escanear e processar códigos de barras. | `MainActivity.java` |
| **Autenticação de Usuário** | Sistema completo de login e registro de novos usuários. | `LoginActivity.java`, `NewUserActivity.java`, `Usuario.java` |
| **Comunicação com Backend** | Serviço dedicado para realizar requisições HTTP e sincronizar dados com o servidor. | `HTTPService.java` |
| **Rastreamento de Localização** | Serviço para obter e registrar a localização do usuário durante as operações. | `LocationService.java` |
| **Suporte a Múltiplos Idiomas** | O aplicativo está configurado para suportar diversas localidades (i18n). | Múltiplos diretórios `values-xx` em `res/` |
| **Interface de Usuário** | Telas dedicadas para Splash, Login, Registro e a tela Principal. | `activity_splash.xml`, `activity_login.xml`, `activity_new_user.xml`, `activity_main.xml` |

## 🏗️ Estrutura do Projeto

O projeto segue a estrutura padrão de um aplicativo Android, com módulos e pacotes bem definidos para organizar o código-fonte e os recursos.

### Pacotes de Código-Fonte (`com.viaexpressa.scannerbarcode`)

| Pacote | Conteúdo | Propósito |
| :--- | :--- | :--- |
| `activity` | Contém as classes principais da interface do usuário. | Gerencia a interação do usuário e o ciclo de vida das telas. |
| `classes` | Contém modelos de dados e classes utilitárias. | Define a estrutura de dados (ex: `Usuario`) e utilitários de UI (ex: `Portrait`). |
| `service` | Contém classes para operações em segundo plano e comunicação. | Lida com a lógica de negócios, como requisições de rede (`HTTPService`) e localização (`LocationService`). |

### Recursos (`res`)

O diretório `res` contém todos os recursos de interface e localização:

*   **`layout/`**: Arquivos XML para o design das telas (`activity_login.xml`, `activity_main.xml`, etc.).
*   **`drawable/` e `drawable-v24/`**: Imagens, ícones e arquivos XML para definição de estilos visuais e botões.
*   **`anim/`**: Arquivos XML para animações de transição de tela (`push_left.xml`, `push_down.xml`).
*   **`values/`**: Arquivos de configuração de strings, cores, dimensões e estilos, incluindo suporte a internacionalização com diversos arquivos `values-xx`.

## ⚙️ Configuração e Instalação

Para configurar e executar o projeto localmente, siga os passos abaixo:

### Pré-requisitos

*   **Android Studio:** Versão mais recente recomendada.
*   **Android SDK:** Versão compatível com o projeto (verifique o `build.gradle`).
*   **Java Development Kit (JDK):** Versão 8 ou superior.

### Passos de Instalação

1.  **Clonar o Repositório:**
    ```bash
    git clone [URL_DO_REPOSITORIO]
    cd ScannerBarcode
    ```
2.  **Abrir no Android Studio:**
    *   Abra o Android Studio.
    *   Selecione **File > Open** e navegue até o diretório raiz do projeto.
3.  **Sincronizar o Projeto:**
    *   Aguarde o Gradle sincronizar as dependências. Se necessário, clique em **Sync Project with Gradle Files**.

### Configuração de Backend

O aplicativo depende de um serviço de backend para autenticação e sincronização de dados. É necessário configurar a URL base do seu servidor no `HTTPService.java` ou em um arquivo de configuração apropriado (como `strings.xml` ou `buildConfigField` no `build.gradle`).

*   **Local de Configuração Sugerido:** Verifique a classe `HTTPService.java` para a variável que armazena a URL base da API.

## 🌍 Localização (i18n)

O projeto está preparado para suportar múltiplos idiomas, com arquivos de strings dedicados para diversas localidades. Para adicionar um novo idioma, basta criar um novo diretório `values-xx` (onde `xx` é o código do idioma) e adicionar o arquivo `strings.xml` traduzido.
