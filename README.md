# Porsche Sales Intelligence Dashboard

## 1. Descrição

Dashboard analítico estático desenvolvido em HTML5, CSS3 e JavaScript (Vanilla ES6+) com Chart.js para exploração interativa de indicadores, gráficos e registros de vendas automotivas a partir de uma base de dados fictícia higienizada.

> **Aviso de transparência:** Este repositório é um projeto educacional independente, desenvolvido durante estudos práticos na plataforma DIO sobre higienização de dados e visualização web. **Não possui vínculo oficial com a Porsche**, e todos os 100 registros de vendas utilizados em `data.js` são fictícios.

## 2. Contexto e Objetivo

O projeto foi construído para praticar a transformação de uma base tabular com dados inconsistentes (datas malformadas, preços com moedas/formatos mistos, cidades e status sem padronização) em uma interface analítica responsiva capaz de filtrar registros em tempo real e atualizar KPIs, gráficos e insights estratégicos no navegador, sem dependência de back-end.

## 3. Funcionalidades Existentes

- **Filtros combináveis em tempo real:** seleção por modelo, ano do modelo (2020–2026), cidade de venda e método de pagamento, além de busca textual na tabela e botão de limpeza de filtros.
- **Indicadores-chave (KPIs):** faturamento total, quantidade de vendas filtradas, preço médio por veículo e modelo mais vendido.
- **Visualizações interativas (Chart.js):** gráfico de barras com os 10 modelos mais vendidos e gráfico de rosca com distribuição por método de pagamento.
- **Painel de insights estratégicos:** modelos líderes por cidade, cronologia de anos comercializados e análise de popularidade local com ticket médio por cidade.
- **Tabela paginada:** exibição de 10 registros por página com status de entrega estilizado e navegação entre páginas.

## 4. Tecnologias Utilizadas

- HTML5 e CSS3 (CSS Grid, Flexbox e variáveis CSS)
- JavaScript (Vanilla ES6+)
- Chart.js (carregado via jsDelivr CDN)
- Font Awesome 6.4.0 (via cdnjs) e Google Fonts (`Cinzel` e `Inter`)

## 5. Estrutura do Projeto

```text
porsche.teste/
├── index.html      # Estrutura semântica do dashboard, filtros, KPIs, gráficos e tabela
├── styles.css      # Estilização em tema escuro com tokens visuais e regras responsivas
├── app.js          # Estado da aplicação, filtros, cálculo de KPIs, Chart.js e paginação
├── data.js         # Base fictícia de 100 vendas (campos brutos e colunas *Sanitized)
├── .nojekyll       # Arquivo auxiliar para compatibilidade com GitHub Pages
└── README.md       # Documentação técnica
```

## 6. Instruções de Instalação

Não há processo de build nem instalação de dependências locais. Basta clonar o repositório:

```bash
git clone https://github.com/Sparkszpng/porsche.teste.git
cd porsche.teste
```

É necessário acesso à internet no navegador para carregar as bibliotecas externas via CDN (Chart.js, Font Awesome e Google Fonts).

## 7. Instruções de Execução

### Execução local via servidor HTTP estático

Utilize qualquer servidor estático local na raiz do projeto, por exemplo:

```bash
# Com PHP
php -S 127.0.0.1:8765

# Ou com Python
python -m http.server 8765

# Ou com Node.js
npx serve .
```

Em seguida, acesse `http://127.0.0.1:8765` no navegador.

### Preparação para GitHub Pages (publicação manual)

O projeto utiliza exclusivamente arquivos estáticos e caminhos relativos. Para publicar manualmente no GitHub Pages:
1. Acesse `Settings -> Pages` no repositório.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch principal (`main`) e a pasta `/(root)`, depois salve.

## 8. Demonstrações Reais

Foram produzidas capturas reais de execução local (Desktop `1440×900` e Mobile `375×812`) e vídeo demonstrativo de 14,4 segundos mostrando visão geral, filtro por ano (`2024`), filtro por modelo (`Cayenne Coupe`), análises por cidade e tabela paginada. Os arquivos otimizados em PNG, WebP, MP4 e GIF encontram-se preparados no pacote de entrega da V4.1 do portfólio.

## 9. Testes Executados

Testes funcionais e de layout executados em navegador Chromium sobre servidor local (`http://127.0.0.1:8765`), com `0` erros no console e `10/10` requisições HTTP `200 OK`:

- **Visão geral (sem filtros):** 100 de 100 registros | Faturamento `$ 12,827,801` | Preço médio `$ 128,278` | Líder `Cayenne Coupe (4x)` | Página 1 de 10.
- **Filtro por ano (`2024`):** 29 de 100 registros | Faturamento `$ 4,740,800` | Preço médio `$ 163,476` | Líder `Macan GTS (3x)`.
- **Filtro por modelo (`Cayenne Coupe`):** 4 de 100 registros | Faturamento `$ 436,250` | Preço médio `$ 109,063`.
- **Filtros combinados (`Houston` + `Wire Transfer`):** 0 de 100 registros (estado vazio renderizado sem erros).
- **Filtro por pagamento (`Wire Transfer`):** 26 de 100 registros | Faturamento `$ 3,979,450`.
- **Busca textual (`911`):** 23 de 100 registros | Paginação `1 -> 2 -> 1` e botão `Limpar Filtros` validados.

## 10. Aprendizados Técnicos Documentados

- Modelagem de estado em front-end sem framework (`state.allData`, `state.filteredData`, filtros combinados e paginação).
- Integração e recriação controlada de instâncias do Chart.js (`destroy()` antes de renderizar) para evitar sobreposição de canvas.
- Separação entre dados brutos e dados higienizados (`*Sanitized`) em bases de origem heterogênea.
- Auditoria de responsividade em múltiplos viewports (`1440px`, `768px`, `375px`), identificando impactos de `min-width: 0` em layouts Flex/Grid com `<canvas>`.

## 11. Limitações

Problemas observados na auditoria QA da versão original (mantida preservada):
- **Responsividade em mobile (`375px`):** os cards de gráfico não reduzem abaixo de `722px` por ausência de `min-width: 0` no contêiner flex/grid, causando overflow horizontal; o selo do cabeçalho ultrapassa a largura do viewport e o campo de busca ao receber foco expande para `280px`.
- **Desktop (`1440px`):** leve overflow horizontal (~14px) e corte parcial do primeiro rótulo inclinado do eixo X no gráfico de barras.
- **Gráfico de métodos de pagamento:** paleta com 8 cores para 9 métodos distintos em `data.js`, repetindo o vermelho em duas fatias (`Credit Card` e `Crypto Payment`).
- **Animação de KPIs:** `animateValue` não cancela `setInterval` anterior em trocas muito rápidas de filtro.
- **Dados de data:** 24 dos 100 registros fictícios possuem `SaleDateSanitized: "INVALID"` (parte do exercício de higienização), campo não exibido na tabela.
- **CDNs:** Chart.js é importado sem versão fixa (`@4.x`) e requer acesso à internet.

## 12. Referência ao Portfólio Profissional

- Portfólio de Samuel de Melo Chaves: https://portfolio-samuel-de-melo-chaves.figma.site/
- Perfil GitHub: https://github.com/Sparkszpng
