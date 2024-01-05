### Wiki do Repositório

## Clonando o Repositório
Para clonar este repositório, utilize o seguinte comando:

## bash
Copy code
git clone <url_do_repositorio>
Certifique-se de substituir <url_do_repositorio> pela URL real do seu repositório.

## Estrutura de Ramos
Atualmente, o repositório possui apenas um ramo principal:

main: Este é o ramo principal onde o código estável e pronto para produção deve residir. Recomenda-se que todo o desenvolvimento aconteça em branches separados antes de ser mesclado no main.
Políticas de Desenvolvimento/Fluxo
Desenvolvimento no Branch Main
Commits Diretos: Pequenas correções ou ajustes podem ser cometidas diretamente no main.

Branches Separados para Recursos/Fixes: Para funcionalidades ou correções maiores, crie um novo branch a partir do main. Faça suas alterações neste branch e, quando estiver pronto para integração, abra um pedido de pull (pull request).

## Políticas de Desenvolvimento/Fluxo
# Desenvolvimento no Branch Main
* Commits Diretos✅: Pequenas correções ou ajustes podem ser cometidas diretamente no main.

* Branches Separados para Recursos/Fixes🌿: Para funcionalidades ou correções maiores, crie um novo branch a partir do main. Faça suas alterações neste branch e, quando estiver pronto para integração, abra um pedido de pull (pull request).

## Fluxo de Trabalho Básico
* Clone o Repositório🌀: git clone <url_do_repositorio>

* Crie um Branch para sua Tarefa🌱: git checkout -b nome_da_tarefa

* Faça as Modificações Necessárias🛠️

* Adicione e Faça Commit das Alterações💬: git add . e git commit -m "Descrição da alteração"

* Atualize o Branch Main🔄: Antes de mesclar suas alterações, certifique-se de ter a versão mais recente do main. git checkout main e git pull origin main

* Integre suas Alterações ao Main🚀: Abra um Pull Request no GitHub, Bitbucket, ou na plataforma de hospedagem de código-fonte que estiver utilizando.

* Revisão e Mesclagem✔️: Peça a revisão de seus pares, faça as correções necessárias e, quando estiver pronto, o código pode ser mesclado no main.

* Exclua o Branch da Tarefa (Opcional)🗑️: Após a mesclagem, você pode excluir o branch da tarefa se não precisar mais dele: git branch -d nome_da_tarefa

* Lembre-se de adaptar estas instruções de acordo com as necessidades específicas do seu projeto. Se você começar a trabalhar com mais branches ou adotar um fluxo de trabalho mais complexo, essas diretrizes podem ser ajustadas.
