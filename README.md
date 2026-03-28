# Banco de Dados Relacional para Plataforma de Streaming

Este projeto consiste no desenvolvimento e implementação de um banco de dados relacional voltado para uma plataforma de streaming de entretenimento. O sistema foi projetado para centralizar a gestão de assinantes, perfis de usuários, processamento de pagamentos e um catálogo complexo de mídias (filmes e séries).

Projeto desenvolvido como trabalho final acadêmico na Universidade Federal de São Paulo (UNIFESP - ICT).

## Arquitetura e Modelagem

A modelagem do banco de dados resolve problemas reais de plataformas de streaming, incluindo:
* **Gestão de Assinaturas e Pagamentos:** Relacionamento entre Usuários e Planos (com regras de negócio como telas simultâneas e resolução) e Histórico transacional detalhado].
* **Perfis Personalizados:** Entidades fracas dependentes do usuário principal, permitindo múltiplos perfis com classificações de conteúdo individuais.
* **Hierarquia de Catálogo:** Uso de generalização para `Conteúdo` (com dados como título, sinopse, ano) e especializações para `Filmes` e `Séries`. As séries possuem dependências em cascata para `Temporadas` e `Episódios`.
* **Acessibilidade e Metadados:** Estrutura para múltiplos idiomas e legendas , além de indexação por categorias, diretores, artistas e palavras-chave.
* **Interação do Usuário:** Tabelas para suportar funcionalidades como "Minha Lista", "Histórico de Visualização" (com marcação de tempo de parada) e "Avaliações".

## Consultas SQL em Destaque

O arquivo `script.sql` contém diversas consultas para extração de métricas de negócio. Alguns destaques incluem:
* **Análise Financeira:** Cálculo do valor total arrecadado pela plataforma agrupado por método de pagamento usando `SUM`, `COUNT` e `GROUP BY`.
* **Filtros de Qualidade:** Identificação de filmes e séries com média de avaliação superior a 3 estrelas utilizando `AVG` e cláusula `HAVING`.
* **Auditoria de Conteúdo:** Buscas com `LEFT JOIN` para identificar anomalias, como episódios cadastrados que ainda não possuem legendas disponíveis.

## Tecnologias
* SQL
* Modelagem de Dados Relacional

---
*Desenvolvido por Breno Cerqueira Reis Nakamura e Natália Vitória Amaral do Val*.
