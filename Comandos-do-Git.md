Aqui está uma lista de comandos básicos e úteis do Git para gerenciamento de versões de código:

### 1. **Configuração inicial**
- **`git config --global user.name "Seu Nome"`**: Define seu nome de usuário.
- **`git config --global user.email "seuemail@exemplo.com"`**: Define seu e-mail.
- **`git config --global core.editor "editor"`**: Define o editor padrão (como `vim`, `nano`, etc.).

### 2. **Inicialização e clonagem de repositórios**
- **`git init`**: Inicializa um novo repositório Git no diretório atual.
- **`git clone <url>`**: Clona um repositório remoto para o diretório local.

### 3. **Status e informações**
- **`git status`**: Mostra o estado atual do repositório (arquivos modificados, não rastreados, etc.).
- **`git log`**: Exibe o histórico de commits.
- **`git diff`**: Mostra as diferenças entre as versões de arquivos.
- **`git show <commit_id>`**: Exibe informações detalhadas sobre um commit específico.

### 4. **Trabalhando com arquivos**
- **`git add <arquivo>`**: Adiciona arquivos específicos à área de stage para o próximo commit.
- **`git add .`**: Adiciona todos os arquivos modificados à área de stage.
- **`git commit -m "Mensagem do commit"`**: Realiza um commit com uma mensagem.
- **`git commit -a`**: Comita automaticamente todos os arquivos que foram modificados ou deletados (não adiciona arquivos não rastreados).
- **`git rm <arquivo>`**: Remove um arquivo do repositório e do sistema de arquivos.

### 5. **Branches (ramificações)**
- **`git branch`**: Lista todas as branches locais.
- **`git branch <nome_da_branch>`**: Cria uma nova branch.
- **`git checkout <nome_da_branch>`**: Muda para a branch especificada.
- **`git checkout -b <nome_da_branch>`**: Cria e muda para uma nova branch.
- **`git merge <nome_da_branch>`**: Mescla a branch especificada na branch atual.
- **`git branch -d <nome_da_branch>`**: Deleta uma branch local.

### 6. **Repositórios remotos**
- **`git remote add origin <url>`**: Adiciona um repositório remoto.
- **`git push`**: Envia os commits locais para o repositório remoto.
- **`git push origin <branch>`**: Envia uma branch específica para o repositório remoto.
- **`git pull`**: Atualiza o repositório local com as alterações do repositório remoto.
- **`git fetch`**: Baixa as alterações do repositório remoto, mas não as aplica automaticamente.
- **`git remote -v`**: Exibe as URLs dos repositórios remotos configurados.

### 7. **Alterações e revertendo commits**
- **`git reset <commit_id>`**: Desfaz os commits após o commit especificado.
- **`git reset --hard`**: Restaura o estado do repositório para o último commit, descartando alterações.
- **`git revert <commit_id>`**: Cria um novo commit que desfaz as mudanças de um commit anterior.

### 8. **Stash (armazenar mudanças temporárias)**
- **`git stash`**: Armazena mudanças temporárias e limpa o diretório de trabalho.
- **`git stash pop`**: Recupera as mudanças armazenadas no stash e as aplica.
- **`git stash list`**: Lista os stashes existentes.

### 9. **Tagging**
- **`git tag <nome_da_tag>`**: Cria uma tag no commit atual.
- **`git tag`**: Lista todas as tags no repositório.
- **`git push origin <tag>`**: Envia uma tag para o repositório remoto.

### 10. **Outros comandos úteis**
- **`git clean -f`**: Remove arquivos não rastreados do diretório de trabalho.
- **`git blame <arquivo>`**: Exibe quem fez as últimas alterações em cada linha de um arquivo.
- **`git reflog`**: Exibe o histórico de referências de HEAD, útil para recuperar commits perdidos.

Esses comandos formam a base do uso do Git no dia a dia. O Git tem uma vasta gama de opções, então explorar a documentação oficial ou usar o comando `git help` pode fornecer mais detalhes sobre cada um.