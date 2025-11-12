# GIT

A principal função de um repo git é gravar um registro preciso da história. Em qualquer momento você pode voltar tempo e ver como seu código era exatamente à uma hora atrás, um dia atrás ou um ano atrás. E ele consegue fazer isso garantindo que os dados contidos naquele commit estão integros ou seja, nunca vamos voltar para um commit com dados corrompidos sem o GIT emitir um aviso. E para guardar tanta história ao mesmo tempo ele faz o possível para economizar espaço.

# Zelando pelo seu repositório

Não escrever mensagens de GIT porcas. Mensagens do tipo: "fixing", "hotfix", "Atualizando" etc. Para ser mais exato podemos fazer esse tipo de mensagem tosca na nossa própria branch e antes de fazer o merge na master evitar passar vergonha escrevendo os commits de forma decente. 
OBS: Sempre corrigir os erros no momento em que se nota o erro.

# Comandos GIT para correção e limpeza de commits:

## Consertar uma mensagem e arquivos de um commit: 

GIT commit --amend

## Remover commits:

Git reset redefine o HEAD atual para o estado especificado. Podemos resetar o HEAD em dois modos principais, soft e hard. Usamos hard quando bangunçamos o código e queremos nos desfazer das modificações -> Soft usamos quando alteramos algo que gostariamos de manter mas queremos resetar os commits.