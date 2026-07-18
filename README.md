# 🌱 AgroFlow AI

> **Inteligência logística para conectar o pequeno produtor ao futuro do agro.**

AgroFlow AI é uma plataforma web MVP (Minimum Viable Product) focada em otimizar a distribuição e logística para pequenos e médios produtores rurais. Utilizando uma interface moderna e simulação de Inteligência Artificial, o sistema ajuda a reduzir desperdícios, prever demandas e calcular economias logísticas.

O projeto foi desenvolvido com **HTML5, CSS3 e JavaScript puro**, utilizando **LocalStorage** para persistência de dados, não necessitando de backend ou banco de dados externo para funcionar.

---

## 🚀 Funcionalidades

### 📊 Dashboard Inteligente
- Visão geral da operação com KPIs em tempo real.
- Gráficos interativos (Chart.js): Produção por produto, Distribuição Regional e Estimativa de Demanda.
- Indicadores de economia prevista e regiões com maior oportunidade.

### 📝 Cadastro de Produção
- Formulário completo para registro de colheitas (Produtor, Produto, Quantidade, Região, Transporte, etc.).
- Tabela dinâmica com ações de **Editar** e **Excluir**.
- Validação de dados e feedback visual via Toasts.

### 🧠 Módulo de Inteligência IA
- Análise automática dos dados cadastrados.
- Geração de insights como: "Demanda alta para milho", "Sugestão de antecipação de distribuição" e "Cálculo de economia logística".
- Simulação de processamento com loading animado.

### 🚛 Logística e Rotas
- Visualização de rotas de distribuição (Origem → Destino).
- Estimativas de distância, custo e tempo.
- Botão **"Otimizar Rota"** que simula cálculos de IA para reduzir custos em até 15%.
- Mapa ilustrativo interativo com pins animados.

### 💬 Chat Agro IA (AgroBot)
- Assistente virtual integrado para tirar dúvidas sobre demanda, custos e produtos.
- Respostas contextuais baseadas nos dados reais cadastrados pelo usuário.
- Histórico de conversas salvo localmente.

### 🕒 Histórico Completo
- Registro de todas as atividades: produções salvas, análises geradas e conversas no chat.
- Interface organizada por abas.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica.
- **CSS3**: Design moderno, tema escuro (Dark Mode), responsividade, animações e Grid/Flexbox.
- **JavaScript (ES6+)**: Lógica de negócio, manipulação do DOM e simulação de IA.
- **LocalStorage**: Persistência de dados no navegador do usuário.
- **Chart.js**: Biblioteca para geração de gráficos dinâmicos.
- **Font Awesome**: Ícones modernos.
- **Google Fonts**: Tipografia Inter.

---

## 📦 Como Usar

Não é necessário instalar dependências ou configurar servidores. O projeto roda diretamente no navegador.

1. **Clone o repositório:**
   ```bash
   https://github.com/matheusvccarvalho/Projeto_SupplyChain_Agro.git
   cd agroflow-ai
