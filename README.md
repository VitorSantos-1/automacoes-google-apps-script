# Automações em Google Apps Script — Utilitários Operacionais para Planilhas

Coletânea de **5 scripts em Google Apps Script (`.gs` / `.js`)** extraídos da rotina operacional de uma rede varejista multi-loja, automatizando auditoria de vencimentos, criação/limpeza de abas mensais, validação de recebimento no CPD e manutenção de ofertas no Google Sheets.

> **Nota de confidencialidade:** os scripts deste repositório foram padronizados para demonstração técnica. Nenhuma credencial, ID de planilha de produção ou dado real de operação foi incluído aqui.

---

## Visão Geral

Boa parte da operação diária de lojas, CPD e compras ainda depende de planilhas colaborativas no Google Sheets. O problema é que planilhas compartilhadas sem travas programáticas sofrem com erros de digitação, fórmulas apagadas, abas mensais criadas fora do padrão e acúmulo de histórico antigo que deixa o arquivo lento.

Esta coletânea resolve esses gargalos diretamente dentro do ecossistema **Google Workspace**, transformando planilhas operacionais em ferramentas resilientes com validação em tempo real (`onEdit`), rotinas agendadas e proteção dinâmica de colunas.

---

## Contexto de Negócio

Automação não precisa de infraestrutura pesada para gerar retorno imediato: eliminar tarefas manuais repetidas todas as semanas pela equipe de loja, auditoria ou CPD economiza horas operacionais e evita falhas silenciosas (como um produto vencido não movimentado ou uma nota de recebimento lançada na coluna errada).

## O Problema que Resolve

- **Planilhas corrompidas por edição manual:** usuários editam colunas calculadas ou apagam fórmulas acidentalmente.
- **Retrabalho mensal de estrutura:** criação manual de 12 abas mensais a partir de modelos e exclusão manual de abas antigas.
- **Falta de governança no controle de vencimentos:** dificuldade em separar itens já vencidos na matriz principal sem quebrar fórmulas existentes.
- **Validação inconsistente no recebimento do CPD:** ausência de bloqueio automático de valores fora do padrão permitido nas colunas operacionais.

## Público e Decisões Apoiadas

- **Prevenção de Perdas & Auditoria:** garante integridade da planilha de vencimentos, movimentação automática de itens vencidos e geração de relatórios ordenados.
- **Operação de CPD & Recebimento:** assegura padronização nos lançamentos de conferência de notas/cargas.
- **Compras & Marketing de Ofertas:** agiliza limpeza/exclusão controlada de itens em planilhas de mix de ofertas.

## Impacto e Valor Gerado

- **Blindagem de fórmulas e layout:** `onEdit` e `onChange` protegem colunas calculadas (até 1.000 linhas) e restauram integridade automaticamente.
- **Zero retrabalho de calendário:** gera automaticamente todas as abas mensais do ano a partir da aba `PADRÃO` e limpa abas ocultas com mais de 30 dias.
- **Performance estável:** varredura em lote (`getValues()`) com controle de concorrência via `LockService`.

---

## Arquitetura & Catálogo dos Scripts

```mermaid
flowchart LR
    T["Gatilhos Google Sheets<br/>onOpen, onEdit, onChange e Time-driven"] --> A["auditoria.js<br/>Auditoria & Vencimentos"]
    T --> B["validar_recebimento_cpd.gs<br/>Validação de Colunas CPD"]
    T --> C["criar_abas_mensais.gs & limpar_abas_antigas.gs<br/>Ciclo de Vida de Abas"]
    T --> D["mix_oferta_delete.gs<br/>Manutenção de Ofertas"]
```

### Detalhamento Script a Script

| Arquivo | Módulo / Rotina | Funcionalidade & Regras Implementadas |
| :--- | :--- | :--- |
| **`auditoria.js`** | Auditoria & Vencimentos | Motor completo com `CONFIG` unificado (`Matriz` -> `Vencidos`), `onEditHandler` respeitando filtros visíveis, varredura rápida (`findFirstIncompleteRowFast_`), `moverProdutosVencidos()`, proteção dinâmica de colunas com `LockService`, garantia de integridade de até 1.000 linhas de fórmulas e relatórios (`mostrarAnaliseStatus`, `encontrarDuplicidades`). |
| **`validar_recebimento_cpd.gs`** | Validação de Recebimento CPD | Valida lançamentos nas colunas obrigatórias (`M`, `P` a `U`), aceitando apenas valores permitidos (`1`, `9` ou vazio), ignorando abas administrativas/base (`Banco de dados`) e normalizando textos com `limparTexto()`. |
| **`criar_abas_mensais.gs`** | Provisionamento Mensal | Clona a aba modelo `PADRÃO` para todos os 12 meses do ano corrente (`Janeiro de AAAA` … `Dezembro de AAAA`), atualiza cabeçalhos (`A1` e `D1`), ordena as abas e mantém o template oculto. |
| **`limpar_abas_antigas.gs`** | Retenção & Limpeza | Varre abas ocultas, interpreta datas no padrão `DD/MM` ou `DD/MM/AAAA` via Regex e remove automaticamente abas antigas com mais de `LIMITE_DIAS = 30`. |
| **`mix_oferta_delete.gs`** | Manutenção de Mix de Ofertas | Rotina utilitária para limpeza controlada e remoção de linhas/registros nas planilhas de campanha de ofertas. |

---

## Stack

`Google Apps Script (JavaScript ES5/ES6)` · `Google Sheets API (SpreadsheetApp)` · `LockService` · `Installable Triggers`

---

## Como Implantar em uma Planilha Google

1. Abra a planilha no **Google Sheets** e acesse **Extensões → Apps Script**.
2. Copie o conteúdo do script desejado (ex.: `auditoria.js` ou `criar_abas_mensais.gs`) para o editor.
3. Ajuste as constantes de configuração no topo do arquivo (nomes de abas, `HEADER_ROWS`, colunas editáveis).
4. Salve e execute `onOpen()` (ou configure os gatilhos em **Acionadores** no menu lateral do Apps Script).

---

## Estrutura do Projeto

```text
automacoes-google-apps-script/
├── auditoria.js                 # Sistema completo de auditoria e vencimentos (Matriz -> Vencidos)
├── validar_recebimento_cpd.gs   # Validação de preenchimento e colunas obrigatórias do CPD
├── criar_abas_mensais.gs        # Geração anual das 12 abas mensais a partir de template
├── limpar_abas_antigas.gs       # Limpeza automática de abas ocultas (> 30 dias)
├── mix_oferta_delete.gs         # Remoção controlada de registros em mix de ofertas
└── README.md
```

---

## Autor

**José Vitor Santos Pinheiro** — Análise de Dados, BI & Automação Operacional (Varejo, Indústria e Distribuição).  
Contato: vytorsantt@gmail.com
