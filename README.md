# 🐍 Python Fundamentos

Repositório com exercícios, desafios e mini projetos desenvolvidos durante meus estudos de Python, com foco em fundamentos da linguagem: variáveis, operadores, estruturas condicionais, laços de repetição, listas, tuplas, dicionários, funções, JSON e tratamento de erros.

Parte de uma trilha de estudos voltada para preparação para estágio em desenvolvimento de sistemas.

## 📂 Estrutura do repositório

```
python-fundamentos/
├── 06_login.py              # Sistema de login com bloqueio por tentativas
├── 07_imc.py                # Calculadora de IMC com classificação
├── 08_adivinhacao.py        # Jogo da adivinhação com níveis de dificuldade
├── 09_caixa_eletronico.py   # Simulador de caixa eletrônico
├── listas/
│   ├── exercicios.py
│   └── lista_compras.py     # Sistema de lista de compras com menu
├── dicionarios/
│   └── cadastro.py          # Sistema de cadastro com dicionário de dicionários
├── funcoes/
│   └── biblioteca_matematica.py  # Biblioteca de funções matemáticas com menu
├── json/
│   └── cadastro_json.py     # Sistema de cadastro com persistência em JSON
├── tratamento_erros/
│   ├── exercicios.py
│   ├── imc_protegido.py     # IMC protegido contra entradas inválidas
│   └── adivinhacao_protegido.py  # Jogo da adivinhação protegido
├── modulos/                 # Próximo passo
└── sistema_escolar/         # Próximo passo
```

## ✅ Conteúdos já concluídos

- **Condicionais**: `if`, `elif`, `else`, operadores relacionais e lógicos
- **Laços de repetição**: `while`, `for`, `range()`, `break`, `continue`
- **Listas**: criação, `append()`, `remove()`, `pop()`, `sort()`, percorrer com `for`
- **Tuplas**: criação, índices, `count()`, `index()`
- **Dicionários**: acesso por chave, `.items()`, `update()`, dicionário dentro de dicionário
- **Funções**: `def`, parâmetros, `return`, escopo de variáveis
- **JSON**: `json.dump()`, `json.load()`, persistência de dados em arquivo
- **Tratamento de Erros**: `try`, `except`, `finally`, `raise`, mensagens de erro personalizadas

## 🔜 Próximos passos

- Modularização (`import`, organização em múltiplos arquivos)
- **Projeto:** Sistema Escolar v1
- **Projeto:** Sistema de Biblioteca v1 (repositório próprio: `sistema-biblioteca-python`)

Depois disso, a trilha segue para bancos de dados (SQL), Pandas e projetos maiores de portfólio, em repositórios separados.

## 🎯 Sobre os projetos

Cada arquivo representa um exercício, desafio ou mini projeto, geralmente contendo:
- Um **menu interativo**, quando aplicável
- Tratamento de casos de erro (ex: entradas inválidas, saldo insuficiente, divisão por zero)
- Comentários explicando o propósito do programa

## 🛠️ Como executar

Qualquer um dos arquivos pode ser executado diretamente com Python 3:

```bash
python 06_login.py
```

---

*Repositório em construção como parte de uma trilha de estudos de programação para preparação a vagas de estágio.*
