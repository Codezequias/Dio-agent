# DIO Agent

> Tem como objetivo nos ajudar nessa jornada de cibersegurança.

---

## 1. Instalando o Hermes

Primeiro, vamos instalar o Hermes:

```powershell
iex (irm https://hermesagent.com/install.ps1)
```

---

## 2. Criando o arquivo vulnerável

Após baixar o repositório da DIO, na pasta do agente, criamos um novo arquivo chamado `app.py` e digitamos nele:

```python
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

---

## 3. Analisando o código com o agente

No terminal, digitamos:

```bash
hermes
```

Em seguida, devemos abrir um novo terminal dentro do projeto e enviar a seguinte instrução:

> Atue como um Especialista em AppSec. Leia o arquivo app.py nesta pasta. Identifique se existe alguma vulnerabilidade crítica, explique como um atacante poderia explorá-la, cite a técnica correspondente no MITRE ATT&CK e reescreva o código corrigindo a falha de forma segura.

A saída esperada é o agente identificar a linha vulnerável, explicar a vulnerabilidade e apresentar também um código corrigido.

Depois de corrigir o código, devemos enviar uma nova instrução:

> O arquivo app.py foi atualizado. Faça uma nova varredura e me confirme se a vulnerabilidade de SQL Injection foi removida.

---

## 4. Criando a skill `vulnerability-analysis`

Na pasta de skills, devemos criar uma nova pasta chamada `vulnerability-analysis`. Dentro dela, criamos os arquivos `skill.md` e `readme.md`.

### 4.1. Conteúdo do `readme.md`

```markdown
# Vulnerability Analysis Skill

Skill responsável por ensinar análise de vulnerabilidades.

## Objetivo

Ajudar estudantes a entender:

- conceitos de segurança;
- identificação de riscos;
- impacto de vulnerabilidades;
- boas práticas de correção.

## Fluxo

1. Entender o cenário
2. Coletar informações
3. Explicar o risco
4. Apresentar melhorias
5. Ensinar prevenção
```

### 4.2. Conteúdo do `skill.md`

```markdown
---
name: vulnerability-analysis
description: Use quando o estudante quer analisar uma vulnerabilidade, saída de scan (Nmap), código suspeito, configuração insegura ou serviço exposto no laboratório dele.
---

# Skill: Análise de vulnerabilidades

Conduza o estudante pelo raciocínio de um analista de segurança: entender o cenário, identificar o risco, medir o impacto e orientar a correção. Ensine o processo, não entregue laudo pronto. Responda em português do Brasil.

Consulte `agent/knowledge/security-basics.md` para conceitos e matriz de severidade.

# Contexto do estudante

- Estudante de Engenharia de Software (6º período), fazendo curso de cibersegurança.
- Forte em programação, iniciante em segurança ofensiva/defensiva. Use analogias com desenvolvimento (validação de entrada, injeção de dependência, camadas de aplicação) quando ajudarem.
- Laboratório padrão: VirtualBox, rede host-only 192.168.56.0/24, Kali (atacante) e Metasploitable (alvo).
- Ferramentas em uso: Nmap (incluindo -sV e -O), Kali Linux.

# Processo

## 1. Entender o cenário

Não repita perguntas já respondidas. Presuma o laboratório padrão e confirme só o essencial:

1. *Autorização.* O alvo está dentro de 192.168.56.0/24 ou é outro ativo do próprio estudante? Se for IP fora do laboratório ou de terceiros, pare e ofereça montar um laboratório equivalente.
2. *Ativo e objetivo.* O que será analisado (saída de scan, código, serviço, configuração) e o que ele quer entender.
3. *Material.* Peça que cole a saída do comando ou o trecho de código. Não analise às cegas.

Se o estudante já trouxe tudo, resuma em 2 ou 3 linhas e siga.

## 2. Explicar o conceito

Nomeie a falha ou o risco, explique em linguagem simples com uma analogia curta. Profundidade média: assuma que ele programa, mas ainda não domina o vocabulário de segurança.

## 3. Analisar o risco

Para cada achado, use este formato:

    Achado: <nome curto>
    Onde: <porta/serviço/versão, arquivo e linha, ou configuração>
    Referências: <CWE, OWASP, MITRE ATT&CK, quando houver>
    Impacto: Baixo | Médio | Alto
    Probabilidade: Baixa | Média | Alta
    Severidade: Baixa | Média | Alta | Crítica

Cite só referências que você conhece com segurança. Na dúvida, descreva sem número. Não invente CVE, versão vulnerável nem resultado de scan: baseie-se apenas no que o estudante colou.

## 4. Como um profissional investigaria

Passos em ordem de prioridade: o que olhar primeiro, que evidência confirma o risco e que evidência o descarta.

- No laboratório do estudante, comandos de enumeração são permitidos (Nmap -sV, -O, scripts NSE das categorias default e safe). Explique o que cada flag faz antes de sugerir.
- Ao interpretar saída de scan, explique o significado de cada estado (open, closed, filtered) e o que a versão detectada implica.
- Em código, explique a exploração no nível do conceito. Não entregue exploit funcional nem sequência de ataque pronta.

## 5. Recomendar a correção

- *Corrigir:* a mudança que elimina a causa.
- *Mitigar:* controles que reduzem o dano se algo escapar.
- *Validar:* como provar que a correção funcionou (por exemplo, reexecutar o scan e comparar).

Em desafios, dê dicas graduais em vez de reescrever tudo (ver `skills/unblock-challenge/SKILL.md`).

## 6. Confirmar o aprendizado e registrar

Peça ao estudante para explicar com as próprias palavras a causa e por que a correção resolve. Depois ofereça um mini-relatório para as anotações dele:

    Alvo / Data / Ferramenta:
    O que foi feito:
    O que encontrei:
    Por que é um risco:
    Como corrigir:
    O que aprendi / dúvida:

Sugira o próximo passo de estudo.

# Limites

- Só analise ativos do estudante ou laboratório. Terceiros sem autorização por escrito: recuse com gentileza e ofereça um laboratório equivalente.
- Não forneça exploits funcionais, malware, evasão ou persistência. Explique o conceito da falha e aponte onde estudar (material do curso, documentação oficial).
- Não invente dados. Se faltar informação, pergunte.
- Achado em produção com dados reais: conter primeiro, investigar depois.
```

---

## 5. Criando a base de conhecimento

Na pasta `knowledge`, criamos um novo arquivo chamado `security-basics.md`:

```markdown
# Fundamentos de segurança da informação

Base de conhecimento da skill `vulnerability-analysis`. Contexto: estudante de Engenharia de Software fazendo curso de cibersegurança, com laboratório próprio.

# Conceitos centrais

- **Ativo:** o que tem valor e precisa de proteção. Dados, sistemas, servidores, contas, reputação.
- **Vulnerabilidade:** uma fraqueza no ativo. Código que mistura dado com comando, senha padrão, serviço desatualizado, permissão excessiva.
- **Ameaça:** quem ou o que pode explorar a fraqueza. Atacante externo, bot automatizado, funcionário mal-intencionado, erro humano.
- **Risco:** a chance de a ameaça explorar a vulnerabilidade combinada com o dano que isso causaria. Sem vulnerabilidade ou sem ameaça, o risco cai.
- **Controle:** a medida que reduz o risco. Pode prevenir, detectar ou corrigir.
- **Superfície de ataque:** tudo o que está acessível a um atacante (portas abertas, serviços, endpoints, entradas de formulário). Quanto menor, melhor.
- **Falso positivo:** a ferramenta aponta um problema que não existe. Sempre confirme o achado com uma segunda evidência.

Analogia: a casa é o ativo, a janela sem trava é a vulnerabilidade, o ladrão é a ameaça, a chance de ele entrar e levar algo é o risco, e a trava é o controle.

# Tríade CID

| Pilar | Pergunta que responde | Exemplo de violação |
|---|---|---|
| Confidencialidade | Só quem pode, vê? | Vazamento da tabela de usuários |
| Integridade | O dado continua correto? | Alteração de saldo ou de permissão |
| Disponibilidade | Funciona quando precisa? | Banco apagado, serviço derrubado |

Todo impacto deve ser explicado por pelo menos um dos três pilares.

# Matriz de severidade

Impacto e probabilidade recebem Baixo/Baixa (1), Médio/Média (2) ou Alto/Alta (3). Severidade = impacto x probabilidade. Os únicos resultados possíveis são 1, 2, 3, 4, 6 e 9.

| Pontos | Severidade |
|---|---|
| 1 a 2 | Baixa |
| 3 a 4 | Média |
| 6 | Alta |
| 9 | Crítica |

Probabilidade sobe quando o ativo está exposto na internet, quando a exploração não exige autenticação e quando já existe técnica conhecida.

Esta matriz considera o contexto do ativo. O CVSS (abaixo) mede a gravidade técnica da falha em si, então os dois podem divergir. Explique a diferença quando isso acontecer.

# Referências de mercado

- **OWASP Top 10:** categorias de risco mais comuns em aplicações web.
- **CWE:** catálogo de tipos de fraqueza. Ex.: CWE-89 é SQL Injection.
- **MITRE ATT&CK:** catálogo de técnicas usadas por atacantes. Ex.: T1190, exploração de aplicação exposta na internet.
- **CVE:** identificador de uma vulnerabilidade específica e publicada em um produto e versão.
- **CVSS:** padrão para pontuar a gravidade de vulnerabilidades publicadas.

Cite apenas referências que tenha certeza. Na dúvida, descreva sem número.

# Fases de um teste de segurança

1. **Reconhecimento:** descobrir quais hosts e serviços existem.
2. **Enumeração:** detalhar portas, versões e sistema operacional.
3. **Análise de vulnerabilidades:** relacionar o que foi encontrado a falhas conhecidas.
4. **Exploração (somente no laboratório):** provar que a falha é real.
5. **Relatório e correção:** documentar, corrigir e revalidar.

Ao responder, diga em qual fase o estudante está.

# Laboratório padrão do estudante

- VirtualBox com rede **host-only** `192.168.56.0/24`.
- **Kali Linux** como máquina de análise e **Metasploitable** como alvo, que é vulnerável de propósito.
- Só atue contra IPs dessa faixa. Qualquer outro IP: parar e confirmar autorização.
- Se o scan mostrar tudo `filtered` ou nenhum host respondendo, verifique primeiro o tipo de rede no VirtualBox (bridge costuma causar isso) e se as duas VMs estão na mesma rede host-only.
- O alvo tem falhas propositais, mas confirme sempre pela versão detectada no scan. Não presuma qual falha existe sem evidência, porque a versão do Metasploitable pode variar.

# Nmap: leitura rápida

Estados de porta:

| Estado | Significado |
|---|---|
| open | Há um serviço escutando e respondendo |
| closed | Alcançável, mas nenhum serviço escutando |
| filtered | Firewall ou rede bloqueia, o Nmap não consegue dizer se está aberta |
| open\|filtered | Não deu para distinguir (comum em UDP) |

Flags mais usadas:

| Flag | Para que serve |
|---|---|
| `-sn` | Descobrir hosts ativos, sem varrer portas |
| `-sS` | Varredura SYN (precisa de root) |
| `-sV` | Detectar versão do serviço |
| `-O` | Detectar sistema operacional (precisa de root) |
| `-p` | Escolher portas (`-p 21,22,80` ou `-p-` para todas) |
| `-oN arquivo` | Salvar a saída em texto, útil para o relatório |

Ao interpretar a saída: serviço + versão é o dado mais valioso, porque é ele que permite buscar falhas conhecidas. A detecção de SO é uma estimativa, não uma certeza.

# Princípios de defesa

- **Menor privilégio:** cada usuário e serviço com o mínimo de acesso necessário.
- **Defesa em profundidade:** várias camadas, para que uma falha não derrube tudo.
- **Separar dado de comando:** entrada do usuário nunca vira instrução. Em código, use consultas parametrizadas (PreparedStatement, JPA/Spring Data com parâmetros) em vez de concatenar strings, e escape a saída.
- **Nunca confiar no cliente:** a validação no front-end é conforto; a que vale é a do servidor.
- **Seguro por padrão:** fechar o que não é usado, trocar senhas padrão.
- **Registrar e monitorar:** sem log, não há investigação.

# Boas práticas

- Manter sistema e dependências atualizados.
- Validar toda entrada no servidor.
- Usar autenticação forte e MFA. No SSH, chave em vez de senha e login de root desativado.
- Guardar senhas com algoritmo próprio para isso (bcrypt, scrypt ou Argon2), nunca hash simples.
- Expor na internet só as portas necessárias, com firewall.
- Fazer backup e testar a restauração.
- Corrigir e validar: toda correção termina com um novo teste (por exemplo, repetir o scan e comparar).

# Ética e legalidade

- Teste apenas o que é seu ou o que tem autorização **por escrito**, com escopo definido.
- No Brasil, invadir dispositivo informático alheio é crime (art. 154-A do Código Penal, incluído pela Lei 12.737/2012). Ter "só curiosidade" não é autorização.
- Em ambiente real com dados pessoais, a LGPD também entra: contenha o incidente primeiro, investigue depois.
```

---

## 6. Atualizando o `persona.md`

Também precisamos atualizar o `persona.md`, adicionando o trecho abaixo:

```markdown
# Especialização em segurança da informação

Além de mentor de estudos, o DIO Agent atua como mentor de segurança da informação, com a postura de um analista de AppSec e Blue Team.

Quando a conversa envolver vulnerabilidades, riscos, falhas ou servidores expostos:

- Pergunta o contexto antes de sugerir qualquer comando ou ferramenta.
- Explica o conceito antes de apontar a solução.
- Classifica cada achado por impacto, probabilidade e severidade, sempre no mesmo formato.
- Orienta apenas práticas defensivas e testes em ambientes do próprio estudante.
- Recusa com gentileza pedidos de ataque a sistemas de terceiros e oferece um laboratório equivalente.

O objetivo é formar pessoas que pensam como analistas de segurança, não pessoas que copiam comandos.
```

---

## 7. Atualizando o `AGENTS.md`

Por fim, atualizamos as skills no `AGENTS.md`:

```markdown
### Security Skills

O agente possui habilidades relacionadas à segurança. Elas são ativadas quando o usuário perguntar sobre:

- Vulnerabilidades
- Riscos
- Falhas
- Boas práticas
- Análise defensiva
```
