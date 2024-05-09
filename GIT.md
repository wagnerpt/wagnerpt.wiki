## Conferir mudanças que subirão antes de fazer um PR
O git pull é para atualizar seu ambiente local, pois se não estiver atualizado não refletirá a realidade
```git
git pull
git diff <branch_de_destino>...<branch_do_pull_request> --name-status
```
Exemplo:
```git
git pull
git diff origin/develop...origin/master --name-status
```
Referência: https://git-scm.com/docs/git-diff