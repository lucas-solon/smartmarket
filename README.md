# SmartMarket — Plataforma Web de Consulta e Comparação de Preços em Supermercados

Repositório oficial do projeto **SmartMarket**, desenvolvido no âmbito da unidade curricular de **Projeto de Engenharia Informática** da **Licenciatura em Engenharia Informática** do **ISLA – Instituto Politécnico de Gestão e Tecnologia (Vila Nova de Gaia)**.

* **Estudante:** Lucas Marcus Solon Araújo de Oliveira (`a22407946`)
* **Orientador (Product Owner Académico):** Professor José Augusto Monteiro
* **Estado Atual:** Sprint 1 Concluído (Entregas E1 a E4) | Sprint 2 em Curso

---

## 1. Sobre o Projeto

O **SmartMarket** visa planear e especificar o Produto Mínimo Viável (MVP) de uma plataforma web responsiva de agregação, normalização e comparação transparente de preços de produtos essenciais entre as principais cadeias de supermercados em Portugal (**Continente, Pingo Doce, Mercadona, Auchan, Lidl e Aldi**).

### Problema Abordado
1. **Fragmentação e custo de pesquisa:** Necessidade de consultar múltiplos sites, aplicações ou folhetos para comparar produtos básicos antes da compra.
2. **Falta de normalização unitária:** Embalagens com pesos e volumes distintos dificultam a comparação direta sem o cálculo padronizado por unidade de medida (`€/kg`, `€/L`, `€/un`).
3. **Opacidade na frescura dos dados e cabazes:** Ausência de informação explícita sobre a data/hora da última atualização de cada preço, tipo de preço (base ou promocional) e simulação comparativa de listas completas de compras (cabazes).

### Questão de Investigação
> *Como especificar uma plataforma web de agregação e comparação de preços de supermercado que normalize produtos heterogéneos por unidade de medida, assegure transparência na proveniência e atualidade dos dados e apoie a decisão pré-compra por cabaz, em conformidade com o RGPD?*

---

## 2. Metodologia e Organização

O planeamento segue a metodologia ágil **Scrum** (adaptada a projeto individual com entregas semanais ao domingo) articulada com a **Design Science Research (DSR)**:

| Papel Scrum | Responsável | Função |
| :--- | :--- | :--- |
| **Product Owner Académico** | Prof. José Augusto Monteiro | Validação do âmbito, prioridades, critérios de aceitação e revisão das entregas semanais. |
| **Product Owner Operacional, Scrum Master e Developer** | Lucas Oliveira | Gestão do backlog, investigação, especificação técnica, modelação e preparação do MVP. |

---

## 3. Plano de Entregas (Fase de Planeamento)

| Entrega | Data Limite | Sprint | Documentos | Conteúdo Principal | Estado |
| :---: | :---: | :---: | :---: | :--- | :---: |
| **E1** | 08 nov 2026 | Sprint 1 | Docs 1 a 3 | Ficha de ideia, objetivos (OE1–OE6), âmbito e ambiente de trabalho | Concluído |
| **E2** | 15 nov 2026 | Sprint 1 | Docs 4 a 6 | Questão de investigação, protocolo de pesquisa e referências iniciais | Concluído |
| **E3** | 22 nov 2026 | Sprint 1 | Docs 7 e 8 | Matriz de literatura e análise comparativa de soluções existentes | Concluído |
| **E4** | 29 nov 2026 | Sprint 1 | Docs 9 a 12 | Lacuna e contribuição, metodologia, riscos v1 e enquadramento v1 | Concluído |
| **E5** | 06 dez 2026 | Sprint 2 | Docs 13 a 16 | Stakeholders, personas, Product Vision, Product Backlog e User Stories | Em curso |
| **E6** | 13 dez 2026 | Sprint 2 | Docs 17 a 20 | Requisitos funcionais e não funcionais, casos de uso, DoR e DoD | Pendente |
| **E7** | 20 dez 2026 | Sprint 2 | Docs 21 a 23 | Modelo de dados, arquitetura, wireframes e plano/casos de teste | Pendente |
| **E8** | 03 jan 2027 | Sprint 2 | Docs 24 a 28 | Estimativas, riscos v2, rastreabilidade, roadmap e relatório final | Pendente |

*(Nota: Semana de 21 a 27 de dezembro de 2026 reservada para pausa de Natal, sem entregas.)*

---

## 4. Estrutura do Repositório

```text
smartmarket/
├── README.md                  
├── docs/
│   ├── entregas/              
│   └── diagramas/             
└── src/                       
