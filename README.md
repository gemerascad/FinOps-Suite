# FinOps Suite — Hub de Otimização e Processamento Financeiro

Aplicação Single Page (SPA) desenvolvida com foco em **Soberania de Dados (Data Privacy First)** e automação de rotinas de Contas a Pagar e Controladoria (CSC). Toda a execução ocorre 100% no navegador do usuário (*client-side*), eliminando o envio de documentos fiscais sensíveis para servidores externos.

## Módulos Integrados

1. **Validador de Pagamento & Batch Input:** Extração de metadados de guias e exportação direta para planilha `.xlsx` homologada para carga em lote no SAP.
2. **OCR Financeiro Inteligente:** Visão computacional local (`Tesseract.js`) com suporte a colagem rápida (`Ctrl + V`) para extrair linhas digitáveis de imagens e prints.
3. **Sanitizador de Strings Contábeis:** Higienização em tempo real de códigos de barras, removendo pontos, espaços e máscaras para adequação estrita ao SAP e Elaw.
4. **Consolidador de Lastros (Merge PDF):** Unificação local (`PDF-Lib`) de Notas Fiscais, minutas e comprovantes em um único arquivo PDF auditável, sem limite de volumetria.

## Stack Tecnológica

* **Frontend:** HTML5, Tailwind CSS, Lucide Icons
* **Lógica & Processamento:** JavaScript ES6+ (Sandbox no navegador)
* **Bibliotecas:** Tesseract.js (OCR), PDF-Lib (Manipulação de PDF), SheetJS (Exportação Excel)
