# Manual de Boas Práticas em Ciência de Dados (versão aluno)

> Repositório **didático** para praticar **versionamento com Git/GitHub** e colaborar em um
> manual simples de boas práticas. O foco aqui é **aprender o fluxo** (branches, PRs, code review, issues, actions) e **organizar** um projeto.

**Status:** rascunho de estudo  
**Data:** 24/08/2025

## 🎯 Objetivos do projeto
- Treinar **Git/GitHub** com fluxo básico (branch → commit → PR → review → merge).
- Praticar **estruturação** de um repositório de dados.
- Escrever um manual **curto e direto** com dicas que eu realmente uso no dia a dia.

## 🗂️ Estrutura (inicial)
```
.
├─ data-extract/
│  └─ README.md
├─ data-cleaning/
│  └─ README.md
├─ exploratory-analysis/
│  └─ README.md
├─ modeling/
│  └─ README.md
├─ deployment/
│  └─ README.md
├─ .github/
│  ├─ ISSUE_TEMPLATE/
│  │  ├─ bug_report.md
│  │  └─ feature_request.md
│  └─ workflows/
│     ├─ markdown-lint.yml
│     └─ update-toc.yml
├─ CONTRIBUTING.md
├─ CHANGELOG.md
├─ CODE_OF_CONDUCT.md
├─ .gitignore
└─ README.md  ← este arquivo
```

## 📌 Como contribuir (fluxo simples)
1. Crie uma **issue** dizendo o que deseja alterar.
2. Crie uma **branch** a partir de `main` (ex.: `feat/eda-checklist`).
3. Faça **commits pequenos e claros** (ex.: `docs(eda): adiciona seção de checklist`).
4. Abra uma **Pull Request (PR)** e descreva **o que mudou e por quê**.
5. Responda os comentários do review e ajuste o que for pedido.
6. Quando aprovado, faça **merge** em `main`.

> Dica de estudante: mensagens de commit curtas ajudam muito quando a gente volta no histórico pra entender o que fez. :)

## ✅ Tarefas (checklist rápido)
- [ ] Abrir issues para cada seção com tarefas pequenas.
- [ ] Completar **checklists** de cada pasta.
- [ ] Escrever exemplos curtinhos (preferir antes/depois).
- [ ] Revisar português e padronizar títulos.
- [ ] Fechar PRs com **descrição** e **referência** às issues.

## 🧪 GitHub Actions
- `markdown-lint.yml`: faz uma checagem simples de Markdown (formatação básica).
- `update-toc.yml`: atualiza o sumário dos arquivos `README.md` automaticamente.  
  (Os workflows já estão configurados – ao subir no GitHub eles aparecem na aba **Actions**.)

## 📝 Licença e uso
Repositório didático para fins de **estudo**. Pode usar como base pro seu próprio manual.

---

> PS: tentei deixar o tom bem **aluno** mesmo, direto e sem frescura. Qualquer coisa, abrimos uma issue e melhoramos juntos.
