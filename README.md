# awesome-ai-toolkit

> Curadoria opinativa de ferramentas de produção pra construir com IA — agentes, RAG, backend, chatbots, MCP e observabilidade. Não é lista de tudo que existe: é o que eu recomendo e **quando usar cada uma**.

Mantida por [Hugo Soares](https://github.com/hugosoaresj) — implementação profissional de Claude Code e automação com IA. Ver também: [claude-code-consulting](https://github.com/hugosoaresj/claude-code-consulting).

Estrelas são aproximadas (jul/2026).

---

## 🤖 Agentes / LLM
Frameworks pra orquestrar LLMs em fluxos multi-etapa (tool use, memória, times de agentes).

| Ferramenta | ⭐ | Quando usar |
|---|---|---|
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 37k | Quando o agente precisa de estado, loops, branches e human-in-the-loop de verdade. Padrão em produção (Uber, LinkedIn, Klarna). |
| [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | 54k | Quando o problema divide bem em papéis (pesquisador, revisor, executor). Suporte a MCP nativo. |
| [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai) | 17k | Quando você quer agentes type-safe que plugam num backend Python/FastAPI, com qualquer provider. |
| [microsoft/autogen](https://github.com/microsoft/autogen) | 59k | Padrões de conversa multi-agente maduros; bom pra assistentes conversacionais. |
| [huggingface/smolagents](https://github.com/huggingface/smolagents) | 28k | Quando você quer um "code agent" mínimo (~1.000 linhas) fácil de embutir e auditar. |

## 🔎 RAG / Retrieval
Ingestão → embedding/re-rank → vetor → orquestração. Cada etapa tem a ferramenta certa.

| Ferramenta | ⭐ | Quando usar |
|---|---|---|
| [run-llama/llama_index](https://github.com/run-llama/llama_index) | 51k | O framework RAG de propósito geral (300+ conectores). Comece por aqui. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | 85k | Quando o RAG precisa de parsing pesado de PDF/tabelas/imagens e uma API pronta. |
| [qdrant/qdrant](https://github.com/qdrant/qdrant) | 33.5k | Vector DB rápido com hybrid search; quando latência e escala importam. |
| [Unstructured-IO/unstructured](https://github.com/Unstructured-IO/unstructured) | 15.2k | Pra domar a etapa mais chata: converter 60+ formatos em chunks limpos. |
| [FlagOpen/FlagEmbedding](https://github.com/FlagOpen/FlagEmbedding) | 12k | Embeddings e re-rankers (BGE) — re-ranking é o que eleva a precisão do retrieval. |

## ⚙️ Backend Python / FastAPI
Base de produção pra APIs que servem IA.

| Ferramenta | ⭐ | Quando usar |
|---|---|---|
| [fastapi/full-stack-fastapi-template](https://github.com/fastapi/full-stack-fastapi-template) | 44k | Ponto de partida oficial: FastAPI + SQLModel + PostgreSQL + Docker + JWT. |
| [celery/celery](https://github.com/celery/celery) | 28k | Jobs assíncronos/longos (gerar embeddings, processar arquivos) fora do request. |
| [fastapi/sqlmodel](https://github.com/fastapi/sqlmodel) | 18k | ORM com tipagem forte (SQLAlchemy + Pydantic), do criador do FastAPI. |
| [fastapi-users/fastapi-users](https://github.com/fastapi-users/fastapi-users) | 6.2k | Auth JWT/OAuth pronta — economiza semanas. |
| [aminalaee/sqladmin](https://github.com/aminalaee/sqladmin) | 2.8k | CRUD/admin visual em cima do SQLAlchemy/SQLModel com pouco código. |

## 💬 Chatbots — WhatsApp / Telegram / Discord
| Ferramenta | ⭐ | Quando usar |
|---|---|---|
| [pedroslopez/whatsapp-web.js](https://github.com/pedroslopez/whatsapp-web.js) | ~21k | Bot de WhatsApp rápido de subir (via WhatsApp Web). |
| [EvolutionAPI/evolution-api](https://github.com/EvolutionAPI/evolution-api) | ~9k | API REST de WhatsApp que integra IA, Typebot e Chatwoot — padrão no Brasil. |
| [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys) | ~10k | WhatsApp via WebSocket puro (sem browser), pra bot leve de produção. |
| [python-telegram-bot/python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) | ~29k | Bot de Telegram async em Python puro. |
| [discordjs/discord.js](https://github.com/discordjs/discord.js) | ~27k | Bot de Discord em Node — a referência. |
| [baptisteArno/typebot.io](https://github.com/baptisteArno/typebot.io) | ~9.8k | Construtor visual de fluxo self-host; pluga na Evolution pra chatbot end-to-end. |

## 🧩 Claude / Anthropic / MCP
| Ferramenta | ⭐ | Quando usar |
|---|---|---|
| [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | 89k | Servidores MCP de referência oficiais — pra estudar e clonar padrões. |
| [jlowin/fastmcp](https://github.com/jlowin/fastmcp) | 27k | Pra construir seu próprio servidor/cliente MCP em Python com pouco código. |
| [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk) | 24k | SDK Python oficial do MCP — integração de ferramentas com LLM. |
| [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) | 7.7k | Agentes em cima do Claude Code (tools, hooks, MCP in-process). |
| [lharries/whatsapp-mcp](https://github.com/lharries/whatsapp-mcp) | 5.9k | Plugar WhatsApp no Claude via MCP. |
| [anthropics/anthropic-sdk-python](https://github.com/anthropics/anthropic-sdk-python) | 3.8k | SDK Python oficial da API Claude (messages, tool use, streaming). |

## 📊 Prompt / Avaliação / Observabilidade
Onde "brincar com LLM" vira "colocar em produção".

| Ferramenta | ⭐ | Quando usar |
|---|---|---|
| [vostride/agent-qa](https://github.com/vostride/agent-qa) | ~800 | Pra criar, executar e auto-reparar testes web e mobile em linguagem natural, com memória persistente de execução e integração via MCP. |
| [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy) | 36k | Pra programar e otimizar prompts automaticamente, em vez de tentar na mão. |
| [langfuse/langfuse](https://github.com/langfuse/langfuse) | 31k | Tracing, custo e prompt management self-host — observabilidade de LLM em produção. |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | 23k | Eval e red-teaming de prompt rodando local e em CI/CD. |
| [confident-ai/deepeval](https://github.com/confident-ai/deepeval) | 17k | "Pytest pra LLM": 50+ métricas (hallucination, LLM-as-judge). |
| [explodinggradients/ragas](https://github.com/explodinggradients/ragas) | 15k | Avaliar pipeline RAG (fidelidade, relevância) e gerar dataset de teste. |

## 📚 Listas de referência
| Lista | ⭐ | O que tem |
|---|---|---|
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 122k | 100+ apps rodáveis de RAG, agentes, MCP e voz em Python. |
| [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | 91k | A lista de referência de servidores MCP. |
| [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) | 27k | Lista canônica de LLMs (papers, modelos abertos, runtimes). |
| [Arindam200/awesome-ai-apps](https://github.com/Arindam200/awesome-ai-apps) | 5k | 100+ projetos de RAG, agentes e MCP com código real. |
| [mjhea0/awesome-fastapi](https://github.com/mjhea0/awesome-fastapi) | 11.5k | Extensões, boilerplates e projetos reais de FastAPI. |

---

## Como eu penso a stack
A ferramenta certa muda com o problema, mas a espinha é sempre a mesma:

**ingestão → embedding/re-rank → vetor → orquestração de agente → API → observabilidade.**

E um princípio que carrego pra qualquer automação de IA: **automação precisa de dono.** Montar o sistema é a parte fácil; o valor está em mantê-lo vivo em produção — quando a API muda, o volume cresce e aparece o caso que ninguém previu.

*PRs com sugestões são bem-vindos.*
