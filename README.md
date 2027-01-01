# Jogos — Estrutura de Agentes no Google Antigravity

Organização de agentes de desenvolvimento de videogames, criada em 01/01/2027 a pedido do Juan, no mesmo padrão da estrutura da Íris (`marcbiaggini/iris-antigravity-agent`), para ficar com os desenvolvedores de jogos.

O desenvolvedor é especializado em **Unity e Unreal** e o DevOps é focado em criar esteiras de CI/CD com **GitHub Actions e runners** que geram os builds do jogo e preparam a entrega para a **Steam**, onde o videogame é disponibilizado. O runner próprio da organização é uma **máquina Linux**, onde os builds de Unity e de Unreal rodam. O DevOps também domina **Jenkins** quando um projeto pedir, com o custo e o tempo de máquina apresentados antes de rodar e publicação só após aprovação do Juan, e a organização cobre as duas engines. Cada tarefa declara antes de começar qual engine, qual versão e qual plataforma alvo; as duas engines não se misturam no mesmo entregável sem decisão do Juan.

## As três camadas
1. **IA pessoal (Juan)** — conversa com o Juan, entende o pedido, não executa sozinha o que é externo.
2. **Diretor** — divide o trabalho entre os cargos, monta o plano, mostra para o Juan aprovar e só então libera a execução. Nada é postado, enviado ou pago sem o ok do Juan.
3. **Equipe com cargo** — cada agente tem um cargo, uma instrução própria, ferramentas limitadas e um limite claro do que nunca faz sem aprovação.

## Cargos
| Cargo | Arquivo | Cuida de |
|---|---|---|
| Diretor | `agentes/diretor.md` | plano, divisão, aprovação, acompanhamento |
| Game Design | `agentes/game-design.md` | mecânicas, regras, modos, balanceamento |
| Programação Unity e Unreal | `agentes/programacao-unity-unreal.md` | gameplay, cenas, interface, build nas duas engines |
| Designer Visual | `agentes/designer-visual.md` | sprites e toda a parte visual: personagens, cenários, interface, identidade visual |
| Animação | `agentes/animacao.md` | movimento, timing, transições |
| Departamento Audiovisual | `agentes/audiovisual.md` | conteúdo audiovisual: vídeos e música do jogo, além das apresentações do jogo e do elenco |
| Áudio | `agentes/audio.md` | música, efeitos, voz, dentro do departamento audiovisual |
| QA | `agentes/qa.md` | teste, bug, balanceamento, reteste |
| Publicação | `agentes/publicacao.md` | build, página, loja, lançamento |
| DevOps (CI/CD com GitHub Actions) | `agentes/devops.md` | esteiras de CI/CD com GitHub Actions e runners que geram os builds em Unity e Unreal no runner próprio, uma máquina Linux, e preparam a entrega para a Steam; também domina Jenkins quando um projeto pedir |
| Financeiro e Direitos | `agentes/financeiro-direitos.md` | dinheiro e direitos: licenças de música, fonte e assets, custos e contratos |
| Comunidade e Suporte aos Jogadores | `agentes/comunidade-suporte.md` | comunidade, suporte, avaliações e comunicados aos jogadores |
| Cérebro da Organização | `agentes/cerebro.md` | decisões aprovadas e correções do Juan, para não repetir erro |

## Cérebro da organização
As decisões aprovadas e as correções do Juan ficam em `docs/cerebro/decisoes-e-correcoes.md`. Todo agente lê o cérebro antes de começar uma tarefa, e decisão nova marca a antiga como substituída, sem apagar histórico. As licenças de música, fonte e assets ficam registradas em `docs/licencas.md`, sob o cargo Financeiro e Direitos.


## Como usar no Antigravity
Clone o repositório com uma conta com acesso (`git clone https://github.com/marcbiaggini/jogos-antigravity.git`) e abra a pasta clonada no Google Antigravity. O `AGENTS.md` da raiz é lido como instrução geral, `docs/cerebro/` guarda as decisões aprovadas e correções do Juan, `.agents/rules/` guarda as regras permanentes, `.agents/skills/` guarda uma skill por cargo e `.agents/workflows/` guarda os fluxos repetíveis.

## Regra de ouro
Nada é postado, enviado, publicado, cobrado ou pago sem aprovação explícita do Juan para aquele passo. Preparar é livre; executar para fora, só com ok.
