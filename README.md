# Estudo de Caso: Plataforma de Gestão de Fretamento Web – Máximo Transporte

![Status do Projeto](https://img.shields.io/badge/status-concluído-brightgreen)
![PHP](https://img.shields.io/badge/PHP-8.x-blue)
![MySQL](https://img.shields.io/badge/MySQL-8.0-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-cyan)

---

## 📜 Sobre o Projeto

O projeto "Máximo Transporte" foi desenvolvido para solucionar os desafios de um processo de orçamentação de fretamento que era manual, demorado e sujeito a inconsistências. O objetivo foi criar uma plataforma web centralizada para automatizar o cálculo de preços, fornecer uma visão clara da disponibilidade da frota e integrar-se com o sistema de gestão interno da empresa (ERP Sorges), agilizando todo o ciclo de vendas.

---

## ✨ Funcionalidades em Destaque

### 1. Motor de Cálculo de Orçamentos Automático
O coração do sistema é um robusto motor de cálculo em PHP que processa solicitações e gera preços precisos, considerando:
- **Custos de Rota:** Integração com a API QualP para obter distância e valor de pedágios em tempo real.
- **Custos Operacionais:** Custo de combustível (com preços configuráveis), alimentação do motorista (baseado na duração da viagem) e comissões.
- **Regras de Negócio:** Margens de lucro dinâmicas que se ajustam com base no tipo e duração da viagem.

### 2. Painel de Administração Avançado
Uma interface completa construída com PHP, Tailwind CSS e JavaScript para o gerenciamento total da operação:
- **Dashboard de Orçamentos:** Visualização em cards de todos os orçamentos, com filtros por ID, status, vendedor e data.
- **Atualização de Disponibilidade em Tempo Real:** A cada carregamento da página, a disponibilidade de veículos para cada orçamento pendente é recalculada, refletindo o estado atual da frota.
- **Editor de Roteiro Dinâmico:** A funcionalidade mais complexa, permitindo que o usuário edite uma viagem, adicione múltiplas paradas e edite o ponto de embarque/destino. Cada alteração no roteiro dispara um recálculo instantâneo de custos e preço via AJAX.
- **Gestão de Frota e Bloqueios:** Módulos CRUD para gerenciar bloqueios de veículos (manutenção, contratos fixos) e um calendário de feriados que afeta as regras de bloqueio.

### 3. Integração com Sistema Interno (ERP Sorges)
- **Saída (Push):** Orçamentos aprovados no painel são formatados em JSON e inseridos em uma tabela de fila, prontos para serem consumidos pelo Sorges.
- **Entrada (Pull):** Um CRON job sincroniza periodicamente os fretamentos confirmados no Sorges, atualizando a base de dados local, que é usada para a verificação de disponibilidade.

### 4. Geração de Propostas e Automações
- **Propostas em PDF:** Geração de propostas comerciais profissionais com um clique, utilizando a biblioteca Dompdf.
- **CRON Jobs:** Automação de tarefas, como a recusa de orçamentos vencidos, mantendo o sistema organizado.

## 🛠️ Tecnologias Utilizadas

* **Backend:** PHP 8, MySQL, API REST
* **Frontend:** JavaScript (ES6+, Fetch API, AJAX), Tailwind CSS, HTML5
* **Bibliotecas e Ferramentas:** Composer, Dompdf
* **Infraestrutura:** Apache, CRON Jobs

## 🧠 Desafios e Aprendizados

O maior desafio foi criar a **verificação de disponibilidade de frota em tempo real**. A solução final cruza dados de três fontes distintas (fretamentos do Sorges, bloqueios manuais e regras recorrentes), garantindo uma visão precisa para a equipe de vendas.

Outro ponto crucial foi a **evolução da arquitetura**, migrando de funcionalidades rígidas como "Desmembrar" para um **Editor de Roteiro** totalmente dinâmico e flexível. Isso exigiu a criação de uma API dedicada (`roteiro_orcamento.php`) e a refatoração completa da interface de edição, resultando em um sistema muito mais robusto e escalável.
