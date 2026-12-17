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

## 📂 Estrutura de Arquivos no Repositório

```text
├── src/
│   ├── ZPAB_SMARTFORMS.abap             # Programa principal
│   ├── ZIAB_SMARTFORMS_TOP.abap         # Declarações globais e classe local
│   ├── ZIAB_SMARTFORMS_CLAS.abap        # Implementação de eventos do ALV
│   ├── ZIAB_SMARTFORMS_FORM.abap        # Subrotinas (Forms)
│   ├── ZFAB_SMARTFORM_VERSION_SAVE.abap # RFC de gravação automática
│   └── ZFAB_SMARTFORM_COMPARE_XML.abap  # Função de comparação de XML
├── docs/
│   └── translations.md                  # Textos (Text Symbols) e mensagens (PT/EN/ES/ZH)
└── README.md
