# Aegro Table — Documentação Técnica Estrutural

> Fonte: Figma · [Aggrid Proposta](https://www.figma.com/design/Qsmj8cLWjmCTSGhuBiNsS0/Aggrid-Proposta?node-id=0-1)
> Extraído em: 2026-03-31

---

## 1. Visão Geral

O componente **Aegro Table** é construído sobre a biblioteca **AG Grid** com tema customizado. Sua estrutura é composta por três grandes zonas anatômicas:

| Zona     | Frame interno     | Descrição                                      |
|----------|-------------------|------------------------------------------------|
| Toolbar  | `TOOLBAR`         | Barra de ações, filtros e busca                |
| Body     | `AG Grid (Row based layout)` | Cabeçalho, linhas de dados e agrupamento |
| Footer   | `Pagination`      | Controles de paginação e contador de registros |

---

## 2. Hierarquia de Componentes

```
_Table
├── TOOLBAR
│   ├── _Barra Superior          ← ações globais, busca, filtro de data
│   └── _Barra Inferior          ← chips de filtros ativos
└── AG Grid (Row based layout)
    ├── Grouping Panel           ← área de arrastar colunas para agrupar
    ├── Grid
    │   ├── Columns and Filter
    │   │   ├── _Header          ← cabeçalhos + linha de filtros inline
    │   │   └── Rows             ← linhas de dados (_Row/*)
    │   └── V-Scrollbar / H-Scrollbar
    └── Pagination
```

---

## 3. Anatomia Detalhada

### 3.1 Toolbar — Barra Superior (`_Barra Superior`)

| Elemento              | Tipo              | Comportamento / Observação                                          |
|-----------------------|-------------------|---------------------------------------------------------------------|
| Botão "Filtro"        | Button + Badge    | Badge numérico indica a quantidade de filtros ativos (ex.: `2`)     |
| Seletor de período    | Calendar Picker   | Modo `Mensal` com navegação por chevrons; exibe mês/ano ativo       |
| Ícone de configuração | Icon Button       | Abre painel de configuração de colunas visíveis                     |
| Ícone de impressão    | Icon Button       | Aciona impressão / exportação                                       |
| Botões de ação (×3)   | Button + Menu     | Ações contextuais com `menu-down`; labels definidos por tela        |
| Botão primário (CTA)  | Button filled     | Ação principal da tela; ex.: `"Novo lote"` com ícone `add`         |
| Campo de busca        | TextField         | Placeholder contextual; ex.: `"Buscar lotes"` com ícone `magnify`  |

### 3.2 Toolbar — Barra Inferior (`_Barra Inferior`)

> Exibe os filtros aplicados como chips removíveis.

| Elemento           | Tipo          | Comportamento                                                              |
|--------------------|---------------|----------------------------------------------------------------------------|
| Filter Chip        | Button-chip   | Contém ícone de entidade, rótulo (`"Lote:"`) + valor (`"#006"`), chevron e botão `×` para remover |
| Botão `+ Filtro`   | Button text   | Adiciona um novo critério de filtro ao conjunto ativo                       |

**Regras de comportamento:**
- Um menu abre automaticamente ao clicar no botão "Filtro" da Barra Superior.
- Cada chip representa um filtro ativo e pode ser removido individualmente pelo botão `close-circle-outline`.
- A Barra Inferior é ocultada quando não há filtros ativos.

---

### 3.3 Grouping Panel

| Elemento  | Comportamento                                                         |
|-----------|-----------------------------------------------------------------------|
| Drop Zone | Texto padrão: `"Drag here to set row groups"` quando vazio            |
| Chip      | Exibido ao soltar uma coluna; contém grip-handle, label, controle de ordenação e botão cancelar |

---

### 3.4 Header (`_Header`)

#### 3.4.1 Colunas (exemplo: tela Estoque de Animais)

| Nº | Label            | Tipo de dado | Ordenável | Filtrável inline |
|----|------------------|--------------|-----------|------------------|
| —  | *(checkbox)*     | Seleção      | —         | —                |
| 1  | ID               | Texto        | Sim       | Sim              |
| 2  | Nome             | Texto        | Sim       | Sim              |
| 3  | Tipo             | Texto        | Sim       | Sim              |
| 4  | Nº animais       | Numérico     | Sim       | Sim              |
| 5  | Peso total (kg)  | Numérico     | Sim       | Sim              |
| 6  | Última pesagem   | Data         | Sim       | Sim              |
| 7  | Data de entrada  | Data         | Sim       | Sim              |
| 8  | Valor (R$)       | Monetário    | Sim       | Sim              |
| 9  | Status           | Texto/Enum   | Sim       | Sim              |
| 10 | Ações            | Ações fixas  | Não       | Não              |

#### 3.4.2 Sub-elementos do Column Header

| Elemento           | Descrição                                                    |
|--------------------|--------------------------------------------------------------|
| Resize Handle      | Alça visual de redimensionamento lateral (pipe)              |
| Checkbox           | Seleciona/deseleciona todas as linhas visíveis               |
| Label              | Texto do cabeçalho da coluna                                 |
| Sorting Control    | Indicador de ordenação (ASC / DESC); troca ao clicar         |
| Advanced Filter Bar| Barra de filtro avançado — construtor visual de expressões   |
| Linha de Filtros   | Inputs inline abaixo dos cabeçalhos (`placeholder: "Input Text"`) |

---

### 3.5 Rows

#### 3.5.1 Anatomia de uma linha (`_Row/*`)

| Elemento     | Descrição                                    |
|--------------|----------------------------------------------|
| Checkbox     | Seleção individual da linha                  |
| Células      | Uma célula por coluna; alinhamento varia por tipo de dado (numérico = direita, texto = esquerda) |
| Coluna Ações | Sempre a última coluna; fixa (pinned right)  |

#### 3.5.2 Exemplo de dados (`_Row/Pecuária`)

| Campo           | Valor de exemplo |
|-----------------|-----------------|
| Checkbox        | 1               |
| ID              | #006            |
| Nome            | Cria 1          |
| Tipo            | Bovino          |
| Nº animais      | 150             |
| Peso total (kg) | 50.000,00       |
| Última pesagem  | 16/10/2025      |
| Data de entrada | 15/01/2025      |
| Valor (R$)      | 270.000,00      |
| Status          | Ativo           |

---

### 3.6 Coluna de Ações

**Regra definida no arquivo:**
> *"Up to 4 actions: 3 open — last one opens a menu with more actions."*

| Posição   | Comportamento                                                                 |
|-----------|-------------------------------------------------------------------------------|
| 1ª a 3ª ação | Botões visíveis diretamente (ex.: download, content-copy, delete)         |
| 4ª ação   | Abre um menu dropdown com ações adicionais (`dots-horizontal`)               |

**Regra complementar:**
> *"Abre um menu com mais opções quando não há espaço"* — quando a largura da coluna é insuficiente para exibir os botões, todos são colapsados em um único botão de menu.

---

### 3.7 Pagination

| Elemento          | Conteúdo / Comportamento                                  |
|-------------------|-----------------------------------------------------------|
| Contador de linhas| Formato: `1 to 20 of 8.618` — mostra intervalo e total   |
| Navegação de páginas | Formato: `Page 1 of 431`                               |
| Controles         | First (`⏮`), Previous (`◀`), Next (`▶`), Last (`⏭`)     |
| Page size         | Seletor dropdown de quantidade de itens por página        |

---

## 4. Estados / Variantes do Componente

| Variante       | Descrição                                                                 |
|----------------|---------------------------------------------------------------------------|
| `Standard`     | Estado padrão sem filtros ou seleção ativa                                |
| `Filter on`    | Um ou mais filtros aplicados; chips exibidos na Barra Inferior            |
| `Bulk action`  | Uma ou mais linhas selecionadas; toolbar pode exibir ações em lote        |
| `Action column`| Coluna de Ações visível; até 4 botões por linha                          |
| `No Search`    | Estado vazio: sem resultados para a busca ou filtros aplicados            |

---

## 5. Aplicações no Aegro

O componente `_Table` é aplicado nas seguintes telas (conforme Page 2 do arquivo):

| Tela                  | Observação                                                  |
|-----------------------|-------------------------------------------------------------|
| Estoque de Animais    | Domínio pecuária; colunas com dados de lotes e animais      |
| Rateios Salvos        | Domínio financeiro; filtros por período                     |
| Categorias Financeiras| Domínio financeiro                                          |
| Colheita              | Domínio agrícola                                            |

> Cada tela apresenta comparação entre o design "As is" (legado) e o "Novo design" com o componente padronizado.

---

## 6. Composição Técnica (AG Grid)

| Propriedade AG Grid     | Valor / Uso observado                                  |
|-------------------------|--------------------------------------------------------|
| Layout                  | Row-based layout                                       |
| Grouping Panel          | Habilitado (`rowGroupPanelShow`)                       |
| Column Resizing         | Habilitado por resize handle                           |
| Column Filter (inline)  | Habilitado (filter row abaixo do header)               |
| Advanced Filter         | Habilitado (builder de expressões)                     |
| Pagination              | Habilitado; server-side indicado pelo total de 8.618 registros |
| Row Selection           | Checkbox por linha + select all no header              |
| Pinned Columns (right)  | Coluna "Ações" fixada à direita                        |
