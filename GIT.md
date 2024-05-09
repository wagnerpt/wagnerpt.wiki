## Conferir mudanças que subirão antes de fazer um PR
- Fazer um git pull para atualizar seu ambiente
- Fazer um git diff
```bash
git pull
git diff origin/develop...origin/master --name-status --check
```