# SAFIN - Sistema de Automação Financeira

Aplicativo desktop para automação do registro de notas fiscais (DANFE) em sistemas ERP, com extração de dados a partir de PDF e XML.

**Versão atual:** 1.0.0

---

## 📋 Sobre

O SAFIN automatiza o processo de lançamento de notas fiscais eletrônicas (DANFE) em um ERP, eliminando o trabalho manual de digitação e reduzindo erros humanos. Ele lê os dados diretamente da nota fiscal (em PDF ou XML), preenche automaticamente todas as etapas necessárias no ERP e ainda é capaz de identificar e tratar sozinho erros que ocorram durante o processo de registro.

### Principais funcionalidades

- **Extração de dados de notas fiscais (DANFE)** a partir de arquivos **PDF**, com o auxílo de tecnologisas como expressões regulares (Regex) avançadas, pdfpubler e camelot
- **Extração de dados a partir de arquivos XML** da nota fiscal
- **Integração com o ERP**, realizando o registro completo da nota:
  - **Cabeçalho** da nota fiscal
  - **Itens**
  - **Parte financeira** (títulos/lançamentos financeiros da nota)
- **Detecção automática de erros** que podem ocorrer durante o registro no ERP
- **Tratamento automático desses erros**, sem necessidade de intervenção manual do usuário
- **Interface gráfica** construída com CustomTkinter
- **Console de log em tempo real**, exibindo o progresso do processamento
- **Multithreading**, com tratamento defensivo de layout para manter a interface responsiva durante o processamento
- **Manipulação dinâmica de campos**, adaptando-se a variações no layout das notas fiscais
- **Atualização automática**: o aplicativo verifica e instala novas versões sozinho, sem exigir reinstalação manual

---

## 🖥️ Requisitos do sistema

- Windows 10 ou superior
- Acesso ao ERP (ambiente onde o registro será realizado)
- Conexão com a internet

Não é necessário ter Python, PyInstaller ou qualquer ferramenta de desenvolvimento instalada para usar o programa.

---

## 📥 Instalação

1. Baixe o instalador `SAFIN_installer.exe` mais recente.
2. Execute o arquivo e siga os passos do assistente de instalação.
3. Ao final, o programa abre automaticamente e cria atalhos na Área de Trabalho e no Menu Iniciar.

Nas próximas vezes, basta abrir o atalho **SAFIN** — o launcher embutido verifica e aplica atualizações automaticamente antes de abrir o programa principal.

### Tecnologias utilizadas

| Camada | Ferramenta |
|---|---|
| Linguagem | Python |
| Interface gráfica | CustomTkinter |
| Extração de dados (PDF) | Regex + PdfPumbler + Camelot |
| Extração de dados (XML) | Parsing de XML |
| Manipulação de dados | Pandas |
| Automação com ERP | Playwright |
| Empacotamento | PyInstaller |
| Instalador | Inno Setup |
| Auto-update | Launcher próprio (Python + Tkinter) |
