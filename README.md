# 📘 GIT — Conceitos e Boas Práticas

## 🧠 O que é e por que usar

A principal função de um repositório Git é **registrar com precisão a história do código**.  
Em qualquer momento, você pode voltar no tempo e ver **como o projeto estava exatamente há uma hora, um dia ou até um ano atrás**.

O Git garante a **integridade dos dados**, ou seja:  
você **nunca voltará para um commit corrompido** sem que o Git emita um aviso.  

Além disso, ele foi projetado para **armazenar grandes quantidades de histórico de forma eficiente**, economizando espaço sempre que possível.

---

## 🧹 Zelando pelo seu repositório

Evite escrever **mensagens de commit genéricas ou descuidadas**, como:
> “fixing”, “hotfix”, “atualizando”, “mudança rápida”, etc.

Essas mensagens não ajudam ninguém (nem você mesmo no futuro) a entender **por que** aquela mudança foi feita.

💡 **Dica prática:**  
Em sua branch pessoal, tudo bem cometer erros ou escrever mensagens simples.  
Mas **antes de fazer o merge** (ex: para a `main` ou `master`), revise seus commits e escreva **mensagens claras, objetivas e explicativas**.

> 🗒️ **Regra de ouro:**  
> Sempre que perceber um erro, **corrija na hora**.  
> Isso evita que ele se espalhe e simplifica a história do repositório.

---

## 🧩 Comandos úteis para corrigir e limpar commits

### 🔧 Corrigir a mensagem ou os arquivos do último commit

```bash
git commit --amend
```

Esse comando permite:

- **Editar a mensagem** do último commit.  
- **Adicionar ou remover arquivos** daquele commit.  

> ⚠️ **Atenção:** use com cuidado — só altere commits **que ainda não foram enviados** (`push`) para o repositório remoto, para evitar conflitos.

---

## 🗑️ Remover ou redefinir commits

```bash
git reset
```

O comando `git reset` redefine o `HEAD` atual para um estado anterior.  
É uma ferramenta poderosa para “voltar no tempo” — mas deve ser usada com atenção.

Existem dois modos principais de resetar:

### 🔹 Modo *soft*

```bash
git reset --soft <commit>
```

- Mantém suas alterações no *staging area* (index).  
- Útil quando você quer **refazer commits**, mas **não perder o trabalho feito**.  

**Exemplo:**
```bash
git reset --soft HEAD~1
```
> Isso desfaz o último commit, mas mantém seus arquivos prontos para um novo commit.

### 🔹 Modo *hard*

```bash
git reset --hard <commit>
```

- **Descarta todas as modificações** no código e redefine o estado do repositório para o commit indicado.  
- Use quando quiser **reverter completamente** para um ponto anterior.

**Exemplo:**
```bash
git reset --hard HEAD~1
```
> Isso apaga o último commit **e** todas as alterações associadas a ele.

> ⚠️ **Cuidado:** o modo `--hard` apaga as mudanças **permanentemente**.  
> Certifique-se de que não há nada importante antes de usá-lo.

---

## ✅ Resumo rápido

| Ação | Comando | O que faz |
|------|----------|-----------|
| Corrigir último commit | `git commit --amend` | Edita a mensagem ou os arquivos do último commit |
| Resetar commits mantendo código | `git reset --soft <commit>` | Remove commits, mas mantém alterações locais |
| Resetar commits descartando tudo | `git reset --hard <commit>` | Remove commits e apaga todas as modificações |