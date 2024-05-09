## Conferir mudanças que subirão antes de fazer um PR
O git pull é para atualizar seu ambiente local, pois se não estiver atualizado não refletirá a realidade
```bash
git pull
git diff origin/develop...origin/master --name-status --check
```