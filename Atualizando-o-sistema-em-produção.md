Passos para atualização do sistema em produção:

1. Conectar a máquina do servidor de produção via SSH utilizando o usuário `lop`:

```bash
$ ssh lop@lop.ect.ufrn.br
```

2. O sistema se encontra dentro da pasta `plataforma-lop` que possui um repositório do git ativo. Deve-se entrar na pasta e executar o comando `git pull` para recuperar o código mais atual do branch `master`.

```bash
$ cd plataforma-lop
$ git pull
```

3. Por fim, o sistema lop utiliza o gerenciador de processos NodeJS [pm2](https://github.com/Unitech/pm2). Podemos listar os processos rodando:

```bash
$ pm2 list
```

Resposta esperada:
```bash
┌──────────┬────┬──────┬───────┬────────┬─────────┬────────┬─────┬────────────┬──────┬──────────┐
│ App name │ id │ mode │ pid   │ status │ restart │ uptime │ cpu │ mem        │ user │ watching │
├──────────┼────┼──────┼───────┼────────┼─────────┼────────┼─────┼────────────┼──────┼──────────┤
│ lop      │ 0  │ fork │ 12472 │ online │ 3       │ 18D    │ 0%  │ 111.9 MB   │ lop  │ disabled │
└──────────┴────┴──────┴───────┴────────┴─────────┴────────┴─────┴────────────┴──────┴──────────┘
 Use `pm2 show <id|name>` to get more details about an app
```

4. Reiniciar o processo do sistema para que as novas atualizações entrem em vigor:

```bash
$ pm2 restart lop
```

5. Por fim, é **muito importante visitar as páginas modificadas** para verificar que tudo está funcionando corretamente enquanto não há um sistema de testes automático.


