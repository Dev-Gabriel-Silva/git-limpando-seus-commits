# GIT

A principal função de um repo git é gravar um registro preciso da história. Em qualquer momento você pode voltar tempo e ver como seu código era exatamente uma hora atrás, um dia atrás ou um ano atrás. E ele consegue fazer isso garantindo que os dados contidos naquele commit estão integros, ou seja, nunca vamos voltar para um commit com dados corrompidos sem o GIT avisar. E para guardar tanta história ao mesmo tempo ele faz o possível para economizar espaço.

# Como zelar pelo seu repositório

Não escrever mensagens de GIT porcas. Mensagens do tipo: ("fixing", "hotfix", "Atualizando") etc. Para ser mais exato podemos fazer esse tipo de mensagem tosca na nossa própria branch e antes de fazer o merge na master escreva como gente.

# Consertar as coisas no momento em que nota o erro!

## Comandos GIT úteis

## Consertando mensagens de commit: 

Git commit --amend

## Consertando commits repetitivos:
Git reset redefine o HEAD atual para o estado especificado. Podemos usar o git reset em dois modos, soft e hard. Hard joga as modificações rastreadas no commit fora e soft deixam as modificações.