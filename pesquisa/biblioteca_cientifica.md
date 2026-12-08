# Biblioteca Científica GAIA — Protocolo (v0.2)

Status: rascunho para validação humana e por revisão adversarial de outras IAs.
Responsável pelo desenho: Jane (Biblio). Dono: Alexandre Brisolla.
Temas iniciais: Ayurveda · Restauração ecológica · Conservação da fauna.

## 1. Objetivo e princípio

Montar uma biblioteca de estudos científicos catalogada, verificada e sistematizada,
com rigor suficiente para sustentar artigos submetidos a revistas internacionais com revisão por pares.

Princípios herdados do módulo de Metodologia Científica (Uezu) e das aulas do Prof. Volpato:

1. **Publicamos conclusões, não dados.** A biblioteca só vira artigo quando responde uma pergunta e chega a uma conclusão nova.
2. **Hipótese e predição vêm antes dos dados** (método hipotético-dedutivo, Popper).
3. **Enquanto houver duas explicações para os mesmos dados, o trabalho não terminou.**
4. **Novidade, metodologia robusta, resultado evidente e apresentação impecável** (os 4 pilares de qualidade internacional).
5. **Não citar o que não foi lido na íntegra.** Priorizar artigos com revisão cega por pares.
6. **Nada de chute:** dado ausente ou ilegível vira `[VERIFICAR]`.
7. **A IA lê e organiza. Quem decide critério é o protocolo, escrito antes.**

## 2. Fluxo (v0.1)

| # | Etapa | Quem faz | Saída | Trava |
|---|---|---|---|---|
| 0 | Pergunta, hipótese, predição falseável, lacuna (novidade esperada) | Alexandre + Jane | `pergunta.md` do tema | Sem isso não busca |
| 1 | Protocolo registrado antes da coleta (critérios de inclusão e exclusão, bases, strings, desenho). Padrões: PRISMA 2020, ROSES | Jane, Alexandre aprova | `protocolo.md` versionado, registro no OSF | Hash/versão fixados antes da busca |
| 2 | Busca com log reproduzível, em duas camadas: descobrir (OpenAlex, Semantic Scholar, Perplexity, Elicit) e ampliar (ChatGPT/Gemini Deep Research) | IA + script | `busca.log.md` (string, data, base, nº de resultados) e fluxograma PRISMA | Toda busca registrada |
| 3 | Deduplicar e verificar DOI no Crossref/OpenAlex | **Script (JS/Python)** | Lista limpa; o que falha vira `[VERIFICAR]` | Determinístico, sem IA |
| 4 | Triagem em duplo: título/resumo e depois texto completo | Humano e IA separados | Decisões com motivo de exclusão; concordância (kappa) | Divergência resolvida por humano |
| 5 | Leitura e extração em ficha estruturada | Claude (SciSpace opcional para leitura humana) | `estudos/<autor-ano-slug>.md` | Ficha marca "texto completo" ou "só resumo" |
| 6 | Qualidade e viés de cada estudo; nível da revista (4 níveis de Volpato) | IA propõe, humano confere | Campos na ficha | Revisor confere números e citações contra o texto |
| 7 | Scite: citações que apoiam e que contradizem | Scite | Campo `scite` na ficha | Pista, não prova |
| 8 | Matriz de explicações alternativas | Claude + humano | `SINTESE.md` | Toda conclusão lista alternativas e o que as descarta |
| 9 | Síntese: meta-análise (R) se comparável, narrativa se não; viés de publicação | Humano + R | `SINTESE.md` | Método definido no protocolo |
| 10 | Escrita em pirâmide (dados, inferências, conclusão), IMRaD, inglês, revista-alvo pelo nível | Alexandre + Claude | Rascunho do artigo | Reporting guideline aplicável |
| 11 | Reprodutibilidade, ética e declaração de uso de IA | Alexandre | Dados e código abertos (Zenodo/GitHub); CEP/SisGen/SISBIO se aplicável | IA não é autora; uso declarado |

## 3. Níveis de evidência e de fonte

**Tipo de fonte (campo `camada`):**
- `A` artigo com revisão por pares (base das conclusões)
- `B` preprint (só contexto, marcar)
- `C` literatura cinzenta: relatórios de think tanks, ONGs, governo, teses e resumos de congresso (só contexto, nunca sustenta conclusão)

**Tipo de estudo (campo `desenho`):** revisão sistemática/meta-análise · ensaio clínico randomizado · experimento manipulativo · estudo observacional · estudo de caso · texto tradicional ou clássico (Ayurveda) · modelagem.

**Nível da revista (Volpato):** 1 regional sem impacto · 2 regional com impacto · 3 impact journal (especialidade) · 4 high-impact journal.

## 4. Ficha de estudo (modelo)

```markdown
---
id: autor-ano-slug
doi: 10.xxxx/xxxxx          # ou [VERIFICAR]
doi_verificado: sim|não|[VERIFICAR]
titulo:
autores:
ano:
revista:
nivel_revista: 1|2|3|4
camada: A|B|C
desenho:
instituicao_pais:
tema: ayurveda|restauracao|fauna
bioma_ou_regiao:
leitura: texto-completo|so-resumo
acesso: aberto|pago
scite: {apoia: N, contradiz: N, menciona: N}   # ou [VERIFICAR]
qualidade:                  # amostra, controle, pseudorreplicação, viés
status: candidato|incluido|excluido
motivo_exclusao:
verificado_por:             # humano que conferiu
---
## Pergunta e hipótese do estudo
## Métodos (3 linhas)
## Resultados-chave (com números e página)
## Conclusão dos autores
## Explicações alternativas possíveis
## Limitações
## Relevância para a nossa pergunta
```

## 5. Estrutura de pastas

```
pesquisa/
  biblioteca_cientifica.md        este protocolo
  <tema>/
    pergunta.md
    protocolo.md                  versionado, com log de emendas
    busca.log.md
    INDEX.md                      tabela de todos os estudos
    SINTESE.md                    consensos, contradições, lacunas
    estudos/<autor-ano-slug>.md
```

## 6. Log de emendas (pivôs do plano)

Todo ajuste de plano depois de iniciada a coleta entra aqui, sem apagar o que veio antes.

| Versão | Data | O que mudou | Por quê | Tipo | Aprovado por |
|---|---|---|---|---|---|
| 0.1 | 07/12/2026 | Protocolo inicial | | | |
| 0.2 | 08/12/2026 | Seção 7 preenchida (Mandala); 7.1 divisão de ofícios com a Jane coordenando; 7.2 transcrições e prompts só no Drive | Decisões do Alexandre | Organização, sem mudança de critério | Alexandre |

Regras:
- **Pivô de método** (base, string, esquema de extração, ferramenta) é permitido, registrado e versionado.
- **Pivô de hipótese depois de ver os dados** vira análise **exploratória** e é assim rotulado no artigo.
- Nunca reescrever critério de inclusão para encaixar um resultado desejado.

## 7. Agente Mandala (engenharia e arquitetura dos dados)

**Onde ele está:** base de agentes do Muvuka (Supabase, tabela `agentes`), slug `ada`, nome Mandala (antes Ada), em Círculo de Gestão › Tecnologia › Desenvolvimento. Status: **planejado**. O papel escrito na ficha é governança, engenharia e qualidade dos dados do banco do Muvuka. Em 04/11/2026 a ficha tinha 0 de 8 itens de configuração: sem mandato, sem skill, sem chat e sem KPI.

**Decisão do Alexandre (08/12/2026):** o papel do Mandala passa a incluir a biblioteca científica.

**O que ele faz aqui:**
- É dono do esquema da ficha (seção 4) e do `INDEX`: campos, vocabulário fechado (camada, desenho, nível da revista) e versão do esquema.
- Faz as validações em código: DOI (etapa 3), campos obrigatórios e vocabulário.
- Mantém o log de emendas (seção 6). Registra todo pivô de método com a versão, propõe pivô com evidência e rotula como exploratório o pivô de hipótese feito depois de ver os dados.
- Cuida da linhagem: cada número da `SINTESE` aponta para a ficha e para a página do estudo.

**O que ele não faz:** ler ou julgar estudo, decidir critério de inclusão e escrever o artigo. Mudança de critério só com o OK do Alexandre.

**Pendente:** o mandato, a skill e o script de validação do Mandala. Eles nascem quando a primeira ficha for gravada.

## 7.1 Quem faz o quê (decisão do Alexandre, 08/12/2026)

Mesmo desenho da Busca, onde a Enola coordena e não é elo: a **Jane coordena** e quatro ofícios fazem o trabalho. Cada agente **nasce quando a sua etapa rodar pela primeira vez**, com mandato e skill no mesmo dia. Até lá, a Jane acumula a etapa sem dono. Quando chegar a hora, o Alexandre dá o nome a cada agente e cria os chats dedicados no Grok e no Claude, local e nuvem.

| Ofício | Etapas | Quando nasce |
|---|---|---|
| Jane (coordena) | 0 pergunta e 1 protocolo; acompanha todas | já existe |
| Leitor | 4 triagem e 5 leitura e ficha | 1ª triagem de um tema |
| Crítico | 6 qualidade e viés, 7 Scite, 8 explicações alternativas | 1ª ficha completa |
| Síntese e estatística | 9 meta-análise (R) ou síntese narrativa | 1º tema com fichas incluídas |
| Redação acadêmica | 10 escrita e 11 reprodutibilidade, ética e uso de IA | 1º rascunho de artigo |
| Mandala | esquema, validações em código, log de emendas (seção 7) | 1ª ficha gravada |
| Sem agente, de propósito | 2 busca com log e 3 conferência de DOI | são script |

O **Revisor Jane** revisa a saída de todos: número com citação literal, DOI e cluster.

## 7.2 Arquivos que ficam fora do repositório (decisão do Alexandre, 08/12/2026)

Transcrições de chat (`transcricao_*.md`) e prompts de troca de chat (`prompt_proximo_*.md`) ficam **só no Google Drive**. O GAIA é público e esses arquivos trazem IDs do Drive e das sessões. Ao clonar o GAIA, acrescentar ao `.gitignore`:

```
# Transcrições e prompts de troca de chat ficam só no Drive (IDs de Drive e de sessão)
**/transcricao_*.md
**/prompt_proximo_*.md
```

## 8. Validação externa do protocolo

1. Revisão adversarial por Grok, ChatGPT, Gemini e Perplexity, todos com o mesmo roteiro: "ache falhas, vieses e lacunas deste protocolo".
2. Concordância entre IAs **não** é validação, porque elas compartilham fontes e erram juntas.
3. Validação que conta: orientador, bibliotecário de revisão sistemática, estatístico.

## 9. Limites conhecidos

- Ferramentas e preços de IA mudam rápido. Reconfirmar antes de assinar.
- Rankings públicos de ferramentas vêm em grande parte de blogs com viés comercial.
- A cobertura do Scite para revistas brasileiras e de Ayurveda não foi confirmada. Testar com 10 artigos.
- Um catálogo sozinho não é publicável. É preciso pergunta, método e conclusão nova.
