# Desempenho assistido e aprendizagem autônoma em exercícios de programação com IA

Revisão bibliográfica narrativa feita para a AV2 de Engenharia de Software da UniCatólica do Rio Grande do Norte (Profa. Luana Dantas, 2026.2). O artigo está no formato de artigo da Sociedade Brasileira de Computação (SBC).

**Autores:** Eduardo de Melo Câmpelo e Layza Thalya da Silva Rosa

**Apresentação (4 min):** https://eduardomelo-dev.github.io/artigo/

## A pergunta

Depois de praticar programação com inteligência artificial generativa, o aluno consegue resolver sozinho um problema novo?

Um código pode passar no juiz automático sem que o aluno saiba explicar por que ele funciona. Por isso, acertar com a IA aberta não é o mesmo que aprender a resolver sem ela.

## Como foi feita

- **Tipo:** revisão bibliográfica narrativa com seleção intencional.
- **Fonte:** SBC OpenLib (SOL), anais de eventos da SBC de 2023 a 2026.
- **Conjunto:** 14 trabalhos, sendo 12 estudos primários e 2 revisões da literatura.
- **O que se registrou em cada estudo:**
  - quem resolveu a tarefa (o modelo, o aluno ou a turma);
  - se a IA estava disponível no momento da medição;
  - o indicador usado;
  - a conclusão que esse indicador permite tirar.

## O que encontramos

Os estudos se dividem em quatro eixos:

| Eixo | Situação | Exemplo |
|---|---|---|
| 1 | A IA resolve sozinha | O ChatGPT teve 71 de 100 problemas aceitos pelo juiz [Souza e Gheyi 2023] |
| 2 | O aluno resolve com a IA aberta | Os acertos no pós-teste subiram de 16,67% para 46,67% [Silva Junior et al. 2023] |
| 3 | A IA dá dicas, não a resposta | Em 79 de 80 pedidos de dica, o aluno tentou de novo por conta própria [Silva et al. 2026] |
| 4 | O aluno segue sem a IA | É o único teste feito sem IA, uma semana depois [Coutinho et al. 2026] |

**O teste mais claro foi o de Coutinho, Gorayeb e Viana Junior (2026), no ENIAC.**

- Participaram 18 alunos, divididos em dois grupos de 9, que resolveram cinco questões em Python. Só um dos grupos usou o ChatGPT.
- Uma semana depois, todos resolveram uma versão levemente modificada das questões, já sem IA.

| Grupo | Dia 1 | 1 semana depois (sem IA) |
|---|---|---|
| Usou o ChatGPT no dia 1 | 4,0 de 5 em 38 min (com IA) | 2,2 de 5 em 57 min (50% mais lento) |
| Nunca usou IA | 2,1 de 5 em 56 min | 3,3 de 5 em 52 min (7% mais rápido) |

Os valores são médias de acertos e de tempo e vêm da Tabela 3 do artigo original.

Os próprios autores apontam limites: a amostra é pequena, não houve pré-teste e não houve teste estatístico.

## Conclusão

A IA ajuda o aluno a acertar, mas as evidências de que ela ensina a resolver sozinho ainda são escassas. Só 1 dos 12 estudos primários testou os alunos sem IA, dias depois da prática.

Para afirmar que houve autonomia, a medida mais direta seria o aluno resolver e justificar uma tarefa nova, individualmente, sem acesso à IA e algum tempo depois da prática.

## Arquivos

| Caminho | Conteúdo |
|---|---|
| [`artigo/Artigo_AV2_Eduardo_Campelo.pdf`](artigo/Artigo_AV2_Eduardo_Campelo.pdf) | Artigo final (PDF, formato SBC) |
| [`artigo/Artigo_AV2_Eduardo_Campelo.docx`](artigo/Artigo_AV2_Eduardo_Campelo.docx) | Artigo editável (Word) |
| [`dados/quadro1_sintese_dos_estudos.csv`](dados/quadro1_sintese_dos_estudos.csv) | Quadro 1: os 14 estudos, quem resolve, se a IA estava na medição, o indicador e o que ele sustenta |
| [`dados/quadro2_indicadores_e_inferencias.csv`](dados/quadro2_indicadores_e_inferencias.csv) | Quadro 2: o que cada tipo de indicador permite inferir |
| [`dados/experimento_coutinho_2026.csv`](dados/experimento_coutinho_2026.csv) | Médias de acertos e de tempo do experimento de Coutinho et al. (2026) usadas na apresentação |
| [`dados/referencias.csv`](dados/referencias.csv) | As 16 referências do artigo com ano e DOI: 14 estudos, a Resolução CNS 510/2016 e a Portaria CNPq 2.664/2026 |
| [`index.html`](index.html) | A apresentação animada, publicada no GitHub Pages |

Os arquivos CSV usam UTF-8 e vírgula como separador. Os números decimais seguem o padrão brasileiro e aparecem entre aspas.

## Como usar a apresentação

| Tecla ou ação | O que faz |
|---|---|
| Setas, clique ou botões no canto | Avança e volta os slides |
| **N** | Mostra o que cada pessoa fala no slide |
| **F** | Entra em tela cheia |
| `#3` no fim do endereço | Abre direto no slide 3 |

## Ética e uso de IA

Este trabalho não envolveu participantes. Todas as fontes são artigos publicados e de acesso público (Resolução CNS nº 510/2016). O artigo traz uma declaração sobre o uso de IA generativa, como pede a Política de Integridade do CNPq (Portaria nº 2.664/2026).
