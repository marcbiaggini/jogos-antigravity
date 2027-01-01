# Mapa da estrutura

```text
                         JUAN
                           |
                    IA PESSOAL
              entende, resume, pergunta
                           |
                        DIRETOR
        divide, monta plano, pede aprovação, acompanha
       /          |            |             \
 GAME DESIGN   PROGRAMAÇÃO   DESIGNER     ANIMAÇÃO
 mecânica/     UNITY E       VISUAL       movimento/
 balanceamento UNREAL        sprites/visual timing
       \          |            |             /
           DEPARTAMENTO        QA
           AUDIOVISUAL         teste/bug/reteste
           vídeos/música/apresent.
              PUBLICAÇÃO        DEVOPS
              build/página/loja Actions+runner Linux→Steam
         FINANCEIRO E DIREITOS   COMUNIDADE E SUPORTE
         licenças/custos/contratos jogadores/avaliações
                        |
                 CÉREBRO DA ORGANIZAÇÃO
          decisões aprovadas e correções do Juan
                    evidência de volta
                           |
                    JUAN VALIDA
```

O desenvolvedor é especializado em Unity e Unreal, e a organização cobre as duas engines: cada tarefa declara engine, versão e plataforma alvo antes de começar, e as duas não se misturam no mesmo entregável sem decisão do Juan.


O cérebro da organização fica em `docs/cerebro/decisoes-e-correcoes.md` e é lido antes de qualquer tarefa, para nenhum agente repetir erro nem desfazer decisão aprovada. As licenças ficam em `docs/licencas.md`, sob Financeiro e Direitos.
