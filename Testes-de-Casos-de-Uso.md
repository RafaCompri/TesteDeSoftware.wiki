# Teste - Adicionar Aluno

- Cenários:

     01 - Fluxo principal

     02 - Fluxo principal + Fluxo alternativo 4.1

     03 - Fluxo principal + Fluxo alternativo 4.2

<html>
<body>
<!--StartFragment-->

Cenário | 01 | 02 | 03
-- | -- | -- | --
Registro Cbj | Válido | Inválido | Não preenchido
Nome | Válido | Válido | Válido
CPF | Válido | Válido | Válido
RG | Válido | Válido | Válido
Órgão Emissor | Válido | Válido | Válido
E-mail | Válido | Válido | Válido
Data de nascimento | Válido | Válido | Válido
Telefone 1 | Válido | Válido | Válido
Telefone 2 | Válido | Válido | Válido
Pós-condição | filiado cadastrado. | Erro: Dados inválidos. | Erro: Dados obrigatórios faltantes.

<!--EndFragment-->
</body>
</html>

## Testes

### Cenário 01

- Certifique-se que o sistema já está na tela inicial ->
- Selecione Cadastrar Aluno ->
- Verifique que todos os campos se encontram vazios ->
- Preencha o campo Registro Cbj : "1234" ->
- Preencha o campo Nome : "Eduardo Vieira" ->
- Preencha o campo CPF : "111.222.333-44" ->
- Preencha o campo RG : "444.333.222-1" ->
- Preencha o campo Órgão Emissor :  "SSP" ->
- Preencha o campo Email : "vierira.edu@outlook.com" ->
- Preencha o campo Data de Nascimento : "12/10/1965" ->
- Preencher Telefone 1 : "(11) 4434-3343" ->
- Preencher Telefone 2 : "(11) 2212-1121" ->
- Confirme o cadastro clicando na opção CONFIRMAR CADASTRO ->
- Confirme o retorno de uma mensagem de confirmação contendo seu número de filiado

### Cenário 02

- Certifique-se que o sistema já está na tela inicial ->
- Selecione Cadastrar Aluno ->
- Verifique que todos os campos se encontram vazios ->
- Preencha o campo Registro Cbj : "1234" ->
- Preencha o campo Nome : "Eduardo Vieira" ->
- Preencha o campo CPF : "111.222.333-44" ->
- Preencha o campo RG : "444.333.222-1" ->
- Preencha o campo Órgão Emissor :  "SSP" ->
- Preencha o campo Email : "vierira.edu@outlook.com" ->
- Preencha o campo Data de Nascimento : "12/10/2030" ->
- Preencher Telefone 1 : "(11) 4434-3343" ->
- Preencher Telefone 2 : "(11) 2212-1121" ->
- Confirme o cadastro clicando na opção CONFIRMAR CADASTRO ->
- Confirme o retorno de uma mensagem indicando que há dados inválidos

### Cenário 03

- Certifique-se que o sistema já está na tela inicial ->
- Selecione Cadastrar Aluno ->
- Verifique que todos os campos se encontram vazios ->
- Preencha o campo Registro Cbj : "1234" ->
- Preencha o campo Nome : "Eduardo Vieira" ->
- Preencha o campo CPF : "111.222.333-44" ->
- Preencha o campo RG : "444.333.222-1" ->
- Preencha o campo Órgão Emissor :  "SSP" ->
- Preencha o campo Email : "vierira.edu@outlook.com" ->
- Preencha o campo Data de Nascimento : "" ->
- Preencher Telefone 1 : "(11) 4434-3343" ->
- Preencher Telefone 2 : "(11) 2212-1121" ->
- Confirme o cadastro clicando na opção CONFIRMAR CADASTRO ->
- Confirme o retorno de uma mensagem afirmando que faltam dados obrigatórios.
 

# Teste - Atualizar Aluno

- Cenários:

     01 - Fluxo principal

     02 - Fluxo principal + Fluxo alternativo 3.1

     03 - Fluxo principal + Fluxo alternativo 6.1

     04 - Fluxo principal + Fluxo alternativo 6.2

<html>
<body>
<!--StartFragment-->

Cenário | 01 | 02 | 03 | 04
-- | -- | -- | -- | --
Registro Cbj | Válido | Não preenchido | Válido | Válido
Nome | Válido | Válido | Inválido | Não preenchido
Pós-condição | Sucesso | Sucesso | Erro: dados inválidos | Erro: dados obrigatórios estão faltando.

<!--EndFragment-->
</body>
</html>

## Testes       

### Canário 01

- Certifique-se que o sistema já está na tela inicial ->
- Tenha um Aluno cadastrado ->
- Selecione Atualizar Aluno ->
- Certifique-se que o campo Nome está vazio ->
- Preencha o campo Nome com "Fabio Pecioli" ->
- Confirme que todos os dados do usuário foram preenchidos ->

  Atualize o nome do aluno

- Preencha o campo Nome com "Pedro Figueira" ->
- Confirme a atualização dos dados clicando em Atualizar Dados ->
- Confirme o retorno de uma mensagem de confirmação de atualização de dados 

### Cenário 02

- Certifique-se que o sistema já está na tela inicial ->
- Tenha um Aluno cadastrado ->
- Selecione Atualizar Aluno ->
- Certifique-se que o campo Registro Cbj está vazio ->
- Confirme a atualização dos dados clicando em Atualizar Dados ->
- Confirme o retorno de uma mensagem de confirmação de atualização de dados 

### Cenário 03

- Certifique-se que o sistema já está na tela inicial ->
- Tenha um Aluno cadastrado ->
- Selecione Atualizar Aluno ->
- Certifique-se que o campo Nome está vazio ->
- Preencha o campo Nome com "789%$#" ->
- Confirme a atualização dos dados clicando em Atualizar Dados ->
- Confirme o retorno de uma mensagem de erro indicando Nome inválido

### Cenário 04

- Certifique-se que o sistema já está na tela inicial ->
- Tenha um Aluno cadastrado ->
- Selecione Atualizar Aluno ->
- Certifique-se que o campo Nome está vazio ->
- Confirme a atualização dos dados clicando em Atualizar Dados ->
- Confirme o retorno de uma mensagem de erro indicando Nome inválido

# Teste - Buscar Aluno

- Cenários:

     01 - Fluxo principal

     02 - Fluxo principal + Fluxo alternativo 4.1



<html>
<body>
<!--StartFragment-->

Cenário | 01 | 02
-- | -- | --
Registro Cbj | Não preenchido | Não preenchido | Válido | Válido
Nome | Preenchido | Preenchido | Inválido | Não preenchido
Pós-condição | Retorna lista de Alunos | Sucesso | Erro: dados inválidos | Erro: dados obrigatórios estão faltando.

<!--EndFragment-->
</body>
</html>




  