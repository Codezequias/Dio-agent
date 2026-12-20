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


> devemos abrir um novo terminal dentro do projeto e mandamos as seguintes instruções:


Atue como um Especialista em AppSec. Leia o arquivo app.py nesta pasta. Identifique se existe alguma vulnerabilidade crítica, explique como um atacante poderia explorá-la, cite a técnica correspondente no MITRE ATT&CK e reescreva o código corrigindo a falha de forma segura.

A saida esperada seria ele identificando a linha e explicando a vulnerabilidade e tambem um codigo corrigido.


Agora devemos mandar uma nova instrução:
O arquivo app.py foi atualizado. Faça um nova varredura e me confirme se a vulnerabilidade de sql injection foi retirada.



Na parte de skill, devemos criar um nova arquivo chamado "vulnerability-analysis"
dentro dele criamos skilol.md e readme.md


# Vulnerability Analysis Skill

Skill responsável por ensinar análise de vulnerabilidades.

## Objetivo

Ajudar estudantes a entender:

- conceitos de segurança;

- identificação de riscos;

- impacto de vulnerabilidades;

boas práticas de correção.

## Fluxo

1. Entender o cenário

2. Coletar informações

3. Explicar o risco

4. Apresentar melhorias

5. Ensinar prevenção
