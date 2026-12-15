# 🌀 Naruto Lore & Power Scaling — Base de Conhecimento RAG (NotebookLM)

> **Projeto de Engenharia de Conhecimento & Retrieval-Augmented Generation (RAG)** desenvolvido no **Google NotebookLM** (Gemini), projetado para indexar, cruzar e auditar técnicas, classificações elementares e escalas de poder (*Power Scaling*) do universo Naruto & Naruto Shippuden.

---

## 📌 Visão Geral e Motivação

Sistemas de IA generativa tradicionais sofrem com alucinações quando questionados sobre domínios densos, subjetivos ou cheios de exceções de regras. Este projeto resolve esse problema aplicando uma arquitetura **RAG (Retrieval-Augmented Generation)** sobre um corpus curado de dados não estruturados.

O objetivo técnico é demonstrar **ingestão multimodal, curadoria de fontes heterogêneas, reconciliação de dados divergentes e rastreabilidade estrita por citações**, transformando conteúdo bruto (vídeos, fóruns e artigos) em uma base de conhecimento analítica e 100% auditável.

### Competências Técnicas Demonstradas
* **Curadoria & Ingestão Multimodal:** Consolidação de transcrições de vídeo, artigos web, discussões de comunidade e notas estruturadas.
* **Grounded Information Retrieval (IR):** Mitigação de alucinações exigindo ancoragem factual e citações inline (`[i]`) em cada resposta.
* **Reconciliação de Fontes Conflitantes:** Engenharia de prompt orientada a cruzar dados de consenso de comunidade (Reddit) com análises editoriais (portais especializados).
* **Taxonomia & Estruturação de Dados:** Mapeamento de entidades, requisitos, custos e classificações (*Ninjutsu, Genjutsu, Taijutsu, Kinjutsu, Kekkei Genkai/Tota*).

---

## 🏗️ Arquitetura do Pipeline RAG

```text
[ Fontes Heterogêneas ]        [ Processamento & Indexação ]         [ Camada de Consulta & Output ]
 ├── 6 Vídeos (YouTube)  ───┐
 ├── 5 Artigos & Fóruns  ───┼──► [ Ingestão & Chunking Vetorial ] ──► [ Motor RAG (Gemini / NotebookLM) ]
 └── 1 Spec Local (.txt) ───┘          (Google NotebookLM)                     │
                                                                               ▼
                                                                 [ Respostas Auditáveis com Citações ]
                                                                 [ Síntese Comparativa & Taxonomia   ]
