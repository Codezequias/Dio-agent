# Dio-agent

### Tem como objetivo nos ajudar nessa jornada de cybersegurança

### Primirio vamos instalar o hermes

```bash
iex (irm https://hermesagent.com/install.ps1)
```
### Apos baixar o repositorio da dio, na parte de agente criamos uma nova index chamada app.py, nela digitamos:

```bash
import sqlite3

def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')
    cursor = conexao.cursor()

    query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"

    cursor.execute(query)
    resultado = cursor.fetchone()
    conexao.close()

    if resultado:
        return "Acesso Permitido!"
    else:
        return "Acesso Negado."

```


no terminal digitamos:

hermes

e mandamos as seguintes instruções:


