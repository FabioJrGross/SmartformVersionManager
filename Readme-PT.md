[![en](https://img.shields.io/badge/lang-en-red.svg)](README.md) [![pt-br](https://img.shields.io/badge/lang-pt--br-green.svg)](Readme-PT.md)

# SAP Smartforms Version Manager

Solução customizada (Z) em ABAP para controle de versionamento histórico de **SAP Smart Forms (`SSFO`)** diretamente no ambiente de desenvolvimento. Permite o armazenamento automático (na liberação de requests) e manual (sob demanda) do conteúdo completo dos formulários em formato XML, além da restauração segura de qualquer versão anterior.

---

## 📋 Funcionalidades

* **Versionamento Automático (via BAdI):** Ao liberar uma Request Principal (*Workbench* `K` ou *Transporte de Cópias* `T`) na `SE09`/`SE10`, o sistema captura automaticamente o XML ativo do Smart Form e grava um snapshot em background (via RFC assíncrona, sem impactar ou bloquear o transporte).
* **Log de Auditoria e Erros:** Registra o autor real da última modificação no formulário (via `STXFADM-LASTUSER` / `FIRSTUSER`) e grava registros de erro com ícone específico caso o objeto esteja inativo ou corrompido no momento da liberação.
* **Versionamento Manual (Checkpoint):** Permite salvar versões sob demanda antes de alterações complexas. Possui verificação inteligente que compara o XML atual com a última versão válida (ignorando metadados voláteis como `<HEADER>` e atributos dinâmicos `ID="..."`), evitando registros duplicados.
* **Restauração Segura (Rollback):** Sobrescreve o Smart Form atual com o XML de qualquer versão válida selecionada, exigindo obrigatoriamente a vinculação a uma Request Workbench (`TR_REQUEST_CHOICE`), respeitando o idioma original do objeto (`TADIR-MASTERLANG`) e regenerando/ativando o formulário automaticamente.
* **Carga Inicial (Baseline):** Rotina para execução em background (`P_OBJ = 'CARGA'`) que varre os formulários Z/Y existentes no ambiente e gera a versão inicial.
* **Filtro de Transportes de Cópia (ToC):** Botão na barra do ALV para alternar a exibição de versões geradas por transportes de cópia.
* **Navegação Integrada:** Botão direto para a transação standard `SMARTFORMS` e *matchcode* (`F4`) customizado com suporte a curingas (`Z*`).

---

## 🏗️ Arquitetura e Objetos Técnicos

| Objeto | Tipo | Descrição / Responsabilidade |
| :--- | :--- | :--- |
| **`ZTBAB_SMART_VERS`** | Tabela Transparente | Repositório central de versões. Armazena metadados de auditoria e o conteúdo integral serializado em `RAWSTRING` (`VERSION_CONTENT`). |
| **`CTS_REQUEST_CHECK`** | Implementação de BAdI | Intercepta `CHECK_BEFORE_RELEASE` na liberação de requests (`K`/`T`), ignora objetos deletados (`OBJFUNC = 'D'`) e dispara a RFC assíncrona. |
| **`ZFAB_SMARTFORM_VERSION_SAVE`** | Módulo de Função (RFC) | Executada via `STARTING NEW TASK ... DESTINATION 'NONE'`. Extrai o XML via `FB_CONVERT_FORM_TO_XML` e persiste na tabela `ZTBAB_SMART_VERS`. |
| **`ZFAB_SMARTFORM_COMPARE_XML`** | Módulo de Função | Compara o XML atual com o último XML válido ignorando tags de cabeçalho e IDs dinâmicos de memória. |
| **`ZPAB_SMARTFORMS`** | Report (ALV) | Interface principal em `cl_gui_docking_container` para consulta, salvamento manual e restauração. |
| **`ZIAB_SMARTFORMS_TOP`** | Include | Declarações globais, constantes de ícones e definição da classe local `ZCL_EVENTS`. |
| **`ZIAB_SMARTFORMS_CLAS`** | Include | Implementação dos eventos da barra de ferramentas (`toolbar`) e comandos (`user_command`) do ALV. |
| **`ZIAB_SMARTFORMS_FORM`** | Include | Rotinas auxiliares (`zf_load_data`, `zf_restore_version`, `zf_search_help`, `zf_load_initial_version`). |
| **`ZLAB01` (055–067)** | Classe de Mensagens | Mensagens informativas, de validação e de log de erro da solução. |

### Estrutura da Tabela `ZTBAB_SMART_VERS`

| Campo | Elemento de Dados | Tipo | Tam. | Chave |
| :--- | :--- | :--- | :---: | :---: |
| `MANDT` | `MANDT` | `CLNT` | 3 | ✅ |
| `OBJ_NAME` | `ZDEAB_SMARTFORM` | `CHAR` | 30 | ✅ |
| `VERSION_NO` | `ZDEAB_VERSION_NO` | `INT4` | 10 | ✅ |
| `TYPE` | `ZDEAB_VERSION_TYPE` | `CHAR` | 4 | |
| `REQUEST` | `ZDEAB_TRANSPORT_REQUEST` | `CHAR` | 20 | |
| `REQ_DESC` | `ZDEAD_REQ_DESC` | `CHAR` | 60 | |
| `CREATED_BY` | `ZDEAB_CREATED_USER` | `CHAR` | 12 | |
| `CREATED_DT` | `ZDEAB_CREATED_DT` | `DATS` | 8 | |
| `CREATED_HR` | `ZDEAB_CREATED_HR` | `TIMS` | 6 | |
| `VERSION_CONTENT` | `ZDEAB_VERSION_CONTENT` | `RAWSTRING` | 0 | |

---

## ⚙️ Compatibilidade

### Requisitos

Antes de iniciar a instalação, verifique os seguintes requisitos:

* **SAP NetWeaver AS ABAP 7.50** ou superior.
* **SAP Smart Forms** habilitado.
* Sistema de transporte **CTS** operacional.
* Autorizações de desenvolvimento e manutenção de objetos ABAP.
* Autorização para criação e liberação de Requests Workbench.
* Acesso às transações `SE11`, `SE37`, `SE38`, `SE19`, `SE09` e `SE10`.

> **Importante:** Esta solução depende de componentes internos do Smart Form Builder, incluindo a classe `CL_SSF_FB_SMART_FORM`. Embora esses recursos estejam disponíveis em ambientes de desenvolvimento ABAP clássico, não são APIs públicas com garantia de compatibilidade entre releases SAP.

### Ambientes Suportados

* A solução é direcionada a ambientes de desenvolvimento ABAP clássico executando **SAP NetWeaver AS ABAP 7.50 ou superior**.
* Foi projetada para sistemas SAP que utilizam a infraestrutura tradicional de transporte CTS e SAP Smart Forms.
* O código-fonte utiliza sintaxe e recursos modernos da linguagem introduzidos no ABAP 7.50 e versões subsequentes. Consequentemente, versões anteriores do ABAP não são suportadas.

### Dependências Técnicas

Os seguintes componentes e objetos standard da SAP são necessários:

| Componente / Objeto | Finalidade |
| :--- | :--- |
| **SAP Smart Forms** | Definição e gerenciamento de formulários. |
| `FB_CONVERT_FORM_TO_XML` | Exporta a definição completa do Smart Form para o formato XML. |
| `CL_SSF_FB_SMART_FORM` | Classe interna do Smart Form Builder utilizada para importação de XML e restauração do formulário. |
| `CTS_REQUEST_CHECK` | BAdI utilizada para interceptar operações de liberação de transporte. |
| `STXFADM` | Fornece metadados do Smart Form, incluindo o último modificador real. |
| `TADIR` | Fornece informações do repositório de objetos e o idioma original. |
| `TR_REQUEST_CHOICE` | Funcionalidade standard para seleção de request de transporte. |
| `ZTBAB_SMART_VERS` | Tabela transparente customizada utilizada como repositório de versões. |

### Limitações e Considerações

* **Release ABAP:** O requisito mínimo é SAP NetWeaver AS ABAP 7.50. Sistemas com versões anteriores não são suportados.
* **Smart Form Builder:** A restauração depende de detalhes internos de implementação da SAP. Alterações nesses componentes em futuros releases SAP podem exigir ajustes na solução.
* **Gerenciamento de Transporte:** O versionamento automático depende do processo clássico de liberação de transporte CTS e da BAdI `CTS_REQUEST_CHECK`.
* **Processamento Assíncrono:** A gravação automática de versões ocorre em uma tarefa RFC assíncrona separada. Consequentemente, não há garantia de que o snapshot esteja disponível imediatamente após a liberação do transporte.
* **Idioma do Objeto:** A restauração respeita o idioma original mantido no diretório de objetos do repositório (`TADIR`).
* **Autorização:** Os usuários devem possuir as autorizações adequadas para acessar Smart Forms, manter requests de transporte e executar as operações de desenvolvimento necessárias.

### Não Suportado

A solução **não** foi projetada para:

* Releases SAP ABAP anteriores ao `7.50`.
* ABAP Cloud / SAP BTP ABAP Environment.
* SAP S/4HANA Cloud Public Edition.
* Ambientes sem a infraestrutura clássica de transporte CTS.

### Aviso de Compatibilidade

Este projeto foi desenvolvido e validado em um ambiente clássico SAP ECC executando **ABAP 7.50**.

Embora a solução tenha como alvo o ABAP 7.50 e superior, a compatibilidade com outros releases SAP e configurações de sistema não foi necessariamente verificada. Em particular, o uso de classes internas do Smart Form Builder significa que ajustes adicionais podem ser necessários ao implantar a solução em diferentes versões do SAP.

---

## 🚀 Instalação

<details>
<summary><b>Clique para expandir o passo a passo detalhado de instalação</b></summary>

<br>

### 1. Criação dos objetos do Dictionary

Utilize a transação `SE11` para criar os elementos de dados e a tabela transparente necessários.

#### 1.1 Elementos de dados

Crie os seguintes elementos de dados, respeitando os tipos e comprimentos:

| Elemento de dados | Tipo de referência | Comprimento |
| :--- | :--- | :---: |
| `ZDEAB_SMARTFORM` | `CHAR` | 30 |
| `ZDEAB_VERSION_NO` | `INT4` | 10 |
| `ZDEAB_VERSION_TYPE` | `CHAR` | 4 |
| `ZDEAB_TRANSPORT_REQUEST` | `CHAR` | 20 |
| `ZDEAD_REQ_DESC` | `CHAR` | 60 |
| `ZDEAB_CREATED_USER` | `CHAR` | 12 |
| `ZDEAB_CREATED_DT` | `DATS` | 8 |
| `ZDEAB_CREATED_HR` | `TIMS` | 6 |
| `ZDEAB_VERSION_CONTENT` | `RAWSTRING` | Variável |

> Os elementos de dados devem possuir suas respectivas descrições e documentação.

#### 1.2 Tabela `ZTBAB_SMART_VERS`

Crie a tabela transparente `ZTBAB_SMART_VERS` com a seguinte estrutura:

| Campo | Elemento de dados | Chave |
| :--- | :--- | :---: |
| `MANDT` | `MANDT` | ✅ |
| `OBJ_NAME` | `ZDEAB_SMARTFORM` | ✅ |
| `VERSION_NO` | `ZDEAB_VERSION_NO` | ✅ |
| `TYPE` | `ZDEAB_VERSION_TYPE` | |
| `REQUEST` | `ZDEAB_TRANSPORT_REQUEST` | |
| `REQ_DESC` | `ZDEAD_REQ_DESC` | |
| `CREATED_BY` | `ZDEAB_CREATED_USER` | |
| `CREATED_DT` | `ZDEAB_CREATED_DT` | |
| `CREATED_HR` | `ZDEAB_CREATED_HR` | |
| `VERSION_CONTENT` | `ZDEAB_VERSION_CONTENT` | |

O campo `VERSION_CONTENT` armazena o conteúdo XML completo do Smart Form em formato binário (`RAWSTRING`). Ative a tabela após concluir sua configuração.

---

### 2. Criação da classe de mensagens

1. Na `SE91`, crie a classe de mensagens `ZLAB01`.
2. Mantenha as mensagens de número `055` a `067` conforme os textos disponibilizados em `docs/translations.md`.

Essas mensagens são utilizadas para apresentar informações, validações e erros durante a execução da solução.

---

### 3. Criação dos módulos de função

Crie os seguintes módulos de função na `SE37`:

| Módulo de função | Responsabilidade |
| :--- | :--- |
| `ZFAB_SMARTFORM_VERSION_SAVE` | Captura e armazena automaticamente uma nova versão do Smart Form. |
| `ZFAB_SMARTFORM_COMPARE_XML` | Compara o XML atual com uma versão previamente armazenada. |

> **Atenção:** Configure `ZFAB_SMARTFORM_VERSION_SAVE` como módulo de função com processamento remoto (**Remote-Enabled Module**), pois ele é executado por meio de RFC assíncrona utilizando `DESTINATION 'NONE'`. O módulo de comparação não necessita dessa configuração.

---

### 4. Criação do programa principal e includes

Na `SE38`, crie o programa principal:

* **`ZPAB_SMARTFORMS`**

Crie também os seguintes includes:

| Include | Responsabilidade |
| :--- | :--- |
| `ZIAB_SMARTFORMS_TOP` | Declarações globais, constantes e definição da classe local `ZCL_EVENTS`. |
| `ZIAB_SMARTFORMS_CLAS` | Implementação dos eventos do ALV. |
| `ZIAB_SMARTFORMS_FORM` | Rotinas auxiliares de consulta, restauração, pesquisa e carga inicial. |

Copie os respectivos fontes disponíveis no diretório `src/` do repositório, associe os includes ao programa principal e ative os objetos após a importação.

---

### 5. Implementação do BAdI `CTS_REQUEST_CHECK`

A solução utiliza o BAdI `CTS_REQUEST_CHECK` para identificar a liberação de Requests Workbench (`K`) e Transportes de Cópias (`T`).

Crie uma implementação utilizando a `SE19` e implemente a lógica de captura automática no método `CHECK_BEFORE_RELEASE`. A implementação deve:

* Identificar os objetos Smart Forms presentes na request.
* Ignorar objetos marcados para exclusão (`OBJFUNC = 'D'`).
* Disparar o módulo `ZFAB_SMARTFORM_VERSION_SAVE` por meio de RFC assíncrona.
* Utilizar `STARTING NEW TASK ... DESTINATION 'NONE'` para executar a gravação independentemente do processo de liberação.

> A implementação do BAdI é indispensável para o funcionamento do versionamento automático.

---

### 6. Carga inicial (Baseline)

Após concluir a instalação, execute o programa `ZPAB_SMARTFORMS` em background, informando:

```text
P_OBJ = 'CARGA'
