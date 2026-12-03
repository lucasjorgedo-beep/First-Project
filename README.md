# Lucas Jorge Domingues — Portfólio de Tecnologia

Portfólio pessoal com projetos práticos de desenvolvimento, dados, automação, inteligência artificial e qualidade de software.

- **GitHub:** [lucasjorgedo-beep](https://github.com/lucasjorgedo-beep)
- **LinkedIn:** [Lucas Jorge Domingues](https://www.linkedin.com/in/lucas-jorge-domingues-6031613a3/)
- **Código do portfólio:** [index.html](index.html)

## Projetos

| Projeto | Área | Tecnologias | Situação |
|---|---|---|---|
| [FinanceControl](projects/finance-control/) | Controle financeiro local | Python, CSV, unittest | 4 testes aprovados localmente |
| [TaskFlow](projects/taskflow/) | Produtividade / CLI | Python, JSON, unittest | 5 testes aprovados localmente |
| [CSV Insights](projects/csv-insights/) | Dados / análise exploratória | Python, CSV, unittest | 3 testes aprovados localmente |
| [Mini E-commerce](projects/mini-ecommerce/) | Desenvolvimento web | HTML, CSS, JavaScript | Protótipo front-end |
| [TestLab QA](projects/testlab-qa/) | Qualidade de software | Python, unittest | 7 testes aprovados localmente |
| [Aurum PromptLab](projects/aurum-promptlab/) | Engenharia de prompt | HTML, CSS, JavaScript | Ferramenta local de montagem de prompts |
| [Snake Game](https://github.com/lucasjorgedo-beep/snake-game) | Desenvolvimento de jogos | C#, Raylib-cs | Código e documentação publicados; build pendente de validação automatizada |

> Os projetos são estudos e protótipos pessoais. Integrações externas, como pagamentos, frete ou APIs de IA, não são apresentadas como se fossem reais.

## Estrutura do repositório

Cada projeto fica em sua própria pasta dentro de `projects/`, com código e documentação próprios. Os projetos Python possuem suítes de testes com `unittest`.

## Executar os projetos Python

Na raiz do repositório:

```bash
# FinanceControl
python projects/finance-control/main.py

# TaskFlow
python projects/taskflow/main.py add "Estudar Python"
python projects/taskflow/main.py list

# CSV Insights
python projects/csv-insights/main.py caminho/para/arquivo.csv
```

## Executar os testes

Na raiz do repositório:

```bash
python -m unittest discover -s projects/finance-control/tests -v
python -m unittest discover -s projects/taskflow/tests -v
python -m unittest discover -s projects/csv-insights/tests -v
python -m unittest discover -s projects/testlab-qa/tests -v
```

Os quatro conjuntos foram executados localmente em 03/12/2026: **19 testes aprovados**. O workflow do GitHub Actions executará novamente essas suítes em novos pushes e pull requests.

## Sobre

Sou estudante de Tecnologia da Informação no CEUNSP e busco uma oportunidade de estágio. Tenho interesse em desenvolvimento, inteligência artificial, automação, análise de dados e testes de software.

Este repositório evolui conforme cada projeto recebe funcionalidades, testes e documentação. As descrições indicam o que está implementado e o que ainda precisa de validação.
