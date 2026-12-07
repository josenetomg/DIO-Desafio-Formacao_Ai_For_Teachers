# Desafio — Formação em IA para Professores

Este repositório organiza o portfólio de projetos práticos desenvolvidos por professores durante a formação em Inteligência Artificial. 
O objetivo é reunir experimentos úteis, materiais reutilizáveis e registros de aprendizagem em uma estrutura clara, consistente e fácil de revisar.

## 1. Objetivo da estrutura

A estrutura deste portfólio deve apoiar três propósitos:

- demonstrar a aplicação prática de IA em situações reais de sala de aula;
- centralizar projetos, documentação, recursos e resultados em um formato reutilizável;
- permitir que participantes, mentores e responsáveis revisem a qualidade, a segurança e o uso pedagógico dos materiais.

Cada projeto deve apresentar claramente o problema educacional, o público, o objetivo de aprendizagem, as ferramentas de IA utilizadas, os procedimentos, os resultados e as limitações.

## 2. Árvore de pastas

Estrutura resumida recomendada:

```text
Desafio_Formacao_IA_For_Teachers/
├── README.md
├── projetos/
│   └── <numero>-<nome-curto>/
│       ├── README.md
│       ├── planejamento/
│       ├── prompts/
│       ├── resultados/
│       └── recursos/
├── modelos/
├── dados/
├── evidencias/
├── orientacoes/
└── revisoes/
```

Pastas iniciais podem ser criadas conforme a necessidade de cada projeto. Não é necessário manter pastas vazias no repositório.

### Significado das pastas

- `projetos/`: projetos práticos organizados individualmente.
- `planejamento/`: contexto, objetivos, público, plano de aula e critérios de avaliação.
- `prompts/`: instruções utilizadas em ferramentas de IA, com título, finalidade e parâmetros relevantes.
- `resultados/`: produtos finais, relatórios de aplicação e registros das experiências.
- `recursos/`: materiais complementares usados ou produzidos, como imagens, planilhas, apresentações e templates.
- `modelos/`: modelos gerais de planejamento, prompts e avaliação reutilizáveis.
- `dados/`: dados anonimizados ou sintéticos necessários aos projetos.
- `evidencias/`: registros de aplicação, autorizações e resultados obtidos com identificação removida.
- `orientacoes/`: políticas internas, boas práticas de uso responsável e instruções de trabalho.
- `revisoes/`: listas de verificação e registros das revisões realizadas.


## 3. Padrão de nomes e exemplos

Use nomes em letras minúsculas, palavras separadas por hífen e caracteres ASCII sempre que possível.

| Item | Padrão | Exemplo |
|---|---|---|
| Projeto | `<numero>-<nome-curto>` | `01-plano-aulas-historia` |
| Documento de projeto | `README.md` | `projetos/01-plano-aulas-historia/README.md` |
| Prompt | `<tema>-<objetivo>.prompt.md` | `prompts/avaliacao-rubrica.prompt.md` |
| Relatório | `<nome>-<data>.md` | `resultados/aplicacao-turma-2026-03-10.md` |
| Evidência | `<projeto>-<tipo>-<data>-anonimizado.ext` | `evidencias/01-feedback-alunos-2026-03-10-anonimizado.pdf` |
| Modelo reutilizável | `modelo-<nome>-v<versao>.md` | `modelos/modelo-avaliacao-v1.md` |

Exemplo de estrutura de um projeto:

```text
projetos/01-plano-aulas-historia/
├── README.md
├── planejamento/
│   └── plano-de-aula.md
├── prompts/
│   └── criacao-atividade-historia.prompt.md
├── resultados/
│   └── aplicacao-turma-2026-03-10.md
└── recursos/
    └── roteiro-discussao.docx
```

## 4. Onde salvar cada tipo de arquivo

| Tipo de arquivo | Local |
|---|---|
| Descrição geral e regras do portfólio | `README.md` |
| Projeto completo | `projetos/<numero>-<nome-curto>/` |
| Contexto, objetivos e plano pedagógico | `projetos/<numero>-<nome-curto>/planejamento/` |
| Prompts utilizados | `projetos/<numero>-<nome-curto>/prompts/` |
| Produtos finais e resultados | `projetos/<numero>-<nome-curto>/resultados/` |
| Apresentações, planilhas, imagens e anexos | `projetos/<numero>-<nome-curto>/recursos/` |
| Templates e formatos reutilizáveis | `modelos/` |
| Dados sintéticos ou anonimizados | `dados/` |
| Evidências anonimizadas de aplicação | `evidencias/` |
| Orientações sobre uso responsável e privacidade | `orientacoes/` |
| Checklists e registros de revisão | `revisoes/` |

Cada projeto deve incluir em seu `README.md`:

- título e breve descrição;
- problema ou necessidade educacional;
- público e disciplina;
- objetivo de aprendizagem;
- ferramenta ou modelo de IA utilizado;
- procedimentos e prompts principais;
- resultado obtido;
- limitações, riscos e ações de mitigação;
- referências, créditos e informações de autoria;
- status do projeto, por exemplo: rascunho, em revisão, aprovado ou concluído.

Não publique dados pessoais, textos identificáveis de alunos, imagens não autorizadas, credenciais ou informações sensíveis. Utilize dados sintéticos ou anonimizados.

## 5. Rotina de revisão e responsáveis

Toda contribuição passa pelas etapas abaixo:

1. **Autor ou autora do projeto** cria ou atualiza os arquivos e declara o status como rascunho.
2. **Revisor pedagógico** verifica objetivos, adequação ao público, coerência didática e viabilidade em sala de aula.
3. **Revisor técnico** verifica prompts, ferramentas, reprodutibilidade, fontes e possíveis limitações.
4. **Responsável por privacidade e segurança** confirma a anonimização de dados e a ausência de informações sensíveis.
5. **Mentor ou coordenador da formação** aprova o projeto e atualiza o status para concluído.

Os registros da revisão devem ser arquivados em `revisoes/`, quando houver um processo formal.

### Lista mínima de verificação

- [ ] O objetivo educacional está explícito.
- [ ] O público e o contexto estão descritos.
- [ ] Os prompts ou procedimentos podem ser compreendidos e reproduzidos.
- [ ] Os resultados são claros e não são apresentados como garantias.
- [ ] Limitações, riscos e vieses foram considerados.
- [ ] Dados pessoais e informações sensíveis foram removidos.
- [ ] Referências, fontes e ferramentas foram indicadas.
- [ ] Direitos de uso e autoria foram respeitados.
- [ ] O projeto foi revisado por responsáveis pedagógicos e técnicos.

As responsabilidades podem ser assumidas por mais de uma pessoa. Quando houver identificação formal de revisores, ela deve constar no README do projeto ou no registro correspondente em `revisoes/`.

## Referências

- [GitHub Quick Start — Repositório com Link para Aulas de Git e GitHub](https://github.com/digitalinnovationone/github-quickstart)
- [GitBook: Formação GitHub Certification — Material textual sobre GitHub](https://aline-antunes.gitbook.io/formacao-fundamentos-github)
- [Documentação do GitHub — Guia completo para uso do GitHub](https://docs.github.com/)
- [GitHub Markdown — Guia específico para Markdown no GitHub](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)