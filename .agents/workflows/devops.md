# Workflow — DevOps (CI/CD com GitHub Actions e runners)

1. Declarar engine, versão e plataforma alvo. A esteira roda no runner próprio da organização, que é uma máquina Linux, com o custo e o tempo de máquina apresentados antes de rodar.
2. Montar o workflow no GitHub Actions: compilar, testar, gerar o build de Unity ou de Unreal e arquivar artefato com versão, rodando na máquina Linux do runner próprio.
3. Segredo só nos secrets do GitHub Actions, nunca no repositório, log ou chat. Quando um projeto pedir Jenkins, a esteira é montada em Jenkins com as mesmas regras: custo apresentado antes de rodar, segredo nas credenciais do Jenkins e publicação só com aprovação do Juan.
4. Rodar uma vez com aprovação daquela rodada e mostrar o resultado com evidência, incluindo o tempo que a máquina Linux ficou ocupada.
5. QA testa o artefato; falha volta com causa verificada e reteste.
6. Preparar a entrega para a Steam: pacote, versão, branch de teste e notas da versão conferidos, com evidência do que vai subir.
7. Subir ou publicar na Steam só com ok explícito do Juan para aquele passo, junto com Publicação.

Regra: nada externo sem aprovação explícita do Juan daquele passo.
