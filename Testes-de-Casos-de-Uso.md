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

### Considerando apenas o aluno Elio Fonseca cadastrado

- Cenários:

     01 - Fluxo principal

     02 - Fluxo principal + Fluxo alternativo 4.1



<html>
<body>
<!--StartFragment-->

Cenário | 01 | 02
-- | -- | --
Registro Cbj | Não preenchido | Não preenchido | 
Nome | Preenchido | Preenchido | Preenchido | 
Pós-condição | Retorna lista de Alunos | Erro | 

<!--EndFragment-->
</body>
</html>

### Cenário 01

- Certifique-se que o sistema já está na tela inicial ->
- Tenha um Aluno cadastrado ->
- Pesquisar Aluno ->
- Verifique que todos os campos estão vazios -> 
- Mantenha o campo Registro Cbj vazio ->
- Preencha com o Nome Elio Fonseca ->
- Buscar ->
- Retorno da lista de possíveis alunos procurados

### Cenário 02

- Certifique-se que o sistema já está na tela inicial ->
- Tenha um Aluno cadastrado ->
- Pesquisar Aluno ->
- Verifique que todos os campos estão vazios -> 
- Mantenha o campo Registro Cbj vazio ->
- Preencha com o Nome Elio da Mota ->
- Buscar ->
- Mensagem de erro

# Teste - Adicionar Professor


- Cenários:

     01 - Fluxo principal

     02 - Fluxo principal + Fluxo alternativo 3.a

     03 - Fluxo principal + Fluxo alternativo 6.a


### Cenário 01

- Certifique-se que o sistema já está na tela inicial ->
- Selecione Cadastrar Professor ->
- Verifique que todos os campos se encontram vazios ->
- Preencha o campo Registro Cbj : "1212" ->
- Preencha o campo Nome : "Pedro da Silva" ->
- Preencha o campo CPF : "111.222.333-44" ->
- Preencha o campo RG : "444.333.222-1" ->
- Preencha o campo Órgão Emissor :  "SSP" ->
- Preencha o campo Email : "pedrosilva@outlook.com" ->
- Preencha o campo Data de Nascimento : "08/08/1993" ->
- Preencher Telefone 1 : "(11) 4434-3343" ->
- Preencher Telefone 2 : "(11) 2212-1121" ->
- Confirme o cadastro clicando na opção CONFIRMAR CADASTRO ->
- Confirme o retorno de uma mensagem afirmando que o cadastro foi realizado

### Cenário 02

- Certifique-se que o sistema já está na tela inicial ->
- Selecione Cadastrar Professor ->
- Verifique que todos os campos se encontram vazios ->
- Preencha o campo Registro Cbj : "1212" ->
- Preencha o campo Nome : "Pedro da Silva" ->
- Preencha o campo CPF : "111.222.333-44" ->
- Preencha o campo RG : "444.333.222-1" ->
- Preencha o campo Órgão Emissor :  "SSP" ->
- Preencha o campo Email : "pedrosilva@outlook.com" ->
- Preencha o campo Data de Nascimento : "08/08/2050" ->
- Preencher Telefone 1 : "(11) 4434-3343" ->
- Preencher Telefone 2 : "(11) 2212-1121" ->
- Confirme o cadastro clicando na opção CONFIRMAR CADASTRO ->
- Confirme o retorno de uma mensagem afirmando que exitem dados invalidos

### Cenário 03

- Certifique-se que o sistema já está na tela inicial ->
- Selecione Cadastrar Professor ->
- Verifique que todos os campos se encontram vazios ->
- Preencha o campo Registro Cbj : "" ->
- Preencha o campo Nome : "Pedro da Silva" ->
- Preencha o campo CPF : "111.222.333-44" ->
- Preencha o campo RG : "444.333.222-1" ->
- Preencha o campo Órgão Emissor :  "SSP" ->
- Preencha o campo Email : "pedrosilva@outlook.com" ->
- Preencha o campo Data de Nascimento : "08/08/2050" ->
- Preencher Telefone 1 : "(11) 4434-3343" ->
- Preencher Telefone 2 : "(11) 2212-1121" ->
- Confirme o cadastro clicando na opção CONFIRMAR CADASTRO ->
- Confirme o retorno de uma mensagem afirmando que exitem dados inválidos

# Teste - Atualizar Professor


- Cenários:

     01 - Fluxo principal

     02 - Fluxo principal + Fluxo alternativo 3.a

     03 - Fluxo principal + Fluxo alternativo 7.a

     04 - Fluxo principal + Fluxo alternativo 7.b


Cenário | 01 | 02 | 03
-- | -- | -- | --
Registro Cbj | Válido | Inválido | Não preenchido
Nome | Válido | Válido | Válido
CPF | Válido | Válido | Inválido
Pós-condição | filiado cadastrado. | Erro: Dados inválidos. | Erro: Dados obrigatórios faltantes.

### Cenário 01

- Certifique-se que o sistema já está na tela inicial ->
- Selecione Atualiza Professor ->
- Verifique que todos os campos se encontram vazios ->
- Preencha o campo Registro Cbj : "1515" ->
- Preencha o campo Nome : "Rodolfo vieira" ->
- Preencha o campo CPF : "111.222.333-44" ->
   
  Confirme que os dados foram automaticamente preenchidos

- preencher com novo nome Vitor Santos
- Atualizar Dados
- Mensagem de retorno confirmando a atualização dos dados

### Cenário 02

- Certifique-se que o sistema já está na tela inicial ->
- Selecione Atualiza Professor ->
- Verifique que todos os campos se encontram vazios ->
- Preencha o campo Registro Cbj : "1515" ->
- Preencha o campo Nome : "Rodolfo vieira" ->
- Preencha o campo CPF : "111.222.333-44" ->
   
  Confirme que os dados foram automaticamente preenchidos

- preencher com novo nome : "%¨&Vitor" ->
- Atualizar Dados ->
- Mensagem de retorno dizendo que possuem dados inválidos 

### Cenário 03

- Certifique-se que o sistema já está na tela inicial ->
- Selecione Atualiza Professor ->
- Verifique que todos os campos se encontram vazios ->
- Preencha o campo Registro Cbj : "1515" ->
- Preencha o campo Nome : "Rodolfo vieira" ->
- Preencha o campo CPF : "111.222.333-44" ->
   
  Confirme que os dados foram automaticamente preenchidos

- preencher com novo nome : "Vitor Santos" ->
- Preencha o campo CPF : "" ->
- Atualizar Dados ->
- Mensagem de retorno dizendo que faltam dados obrigatórios

# Teste - Buscar Professor


- Cenários:

     01 - Fluxo principal

     02 - Fluxo principal + Fluxo alternativo 4.a


<html>
<body>
<!--StartFragment-->

Cenário | 01 | 02
-- | -- | --
Registro Cbj | Preenchido | Não preenchido | 
Nome | Preenchido | Preenchido | Preenchido | 
Pós-condição | Retorna professor | Erro | 

<!--EndFragment-->
</body>
</html>

### Cenário 01

- Certifique-se que o sistema já está na tela inicial ->
- Selecione Buscar Professor ->
- Verifique que todos os campos se encontram vazios ->
- Preencha o campo Registro Cbj : "1515" ->
- Preencha o campo Nome : "Rodolfo vieira" ->
- Preencha o campo CPF : "111.222.333-44" ->
- Buscar Dados ->
- Mensagem de retorno apontando o Professor procurado

#### Cenário 02

- Certifique-se que o sistema já está na tela inicial ->
- Selecione Buscar Professor ->
- Verifique que todos os campos se encontram vazios ->
- Preencha o campo Registro Cbj : "" ->
- Preencha o campo Nome : "Rodolfo vieira" ->
- Preencha o campo CPF : "111.222.333-44" ->
- Buscar Dados ->
- Mensagem de retorno apontando que faltam dados obrigatórios

# Teste - Adicionar Entidade


- Cenários:

     01 - Fluxo principal

     02 - Fluxo principal + Fluxo alternativo 4.a

     03 - Fluxo principal + Fluxo alternativo 4.b



Cenário | 01 | 02 | 03 |
-- | -- | -- | -- |
CNPJ | Preenchido | Não preenchido | Preenchido |
Nome | Preenchido | Preenchido | Inválido | 
Pós-condição | Cadastra entidade | Erro | Erro |

### Cenário 01

- Confirme que a entidade não esteja cadastrada ->
- Vá para Cadastrar Entidade ->
- Verifique que todos os campos são nulos ->
- Preencha o campo CNPJ : "11.222.333/11111-4"
- Preencha o campo NOME : "Centro de treinamento de Muay-Thai Rodrigo Torres"
- Confirme o cadastro
- Mensagem de confirmação do cadastro de entidade

### Cenário 02

- Confirme que a entidade não esteja cadastrada ->
- Vá para Cadastrar Entidade ->
- Verifique que todos os campos são nulos ->
- Preencha o campo CNPJ : ""
- Preencha o campo NOME : "Centro de treinamento de Muay-Thai Rodrigo Torres"
- Confirme o cadastro
- Mensagem de erro informando que faltam dados obrigatórios

### Cenário 03

- Confirme que a entidade não esteja cadastrada ->
- Vá para Cadastrar Entidade ->
- Verifique que todos os campos são nulos ->
- Preencha o campo CNPJ : "11.222.333/11111-4"
- Preencha o campo NOME : "Centro de @treinamento d#e Muay-Thai Rod#rigo Torres"
- Confirme o cadastro
- Mensagem de erro informando que existem dados incorretos

# Teste - Atualizar Entidade


- Cenários:

     01 - Fluxo principal

     02 - Fluxo principal  

     03 - Fluxo principal  



Cenário | 01 | 02 | 03 |
-- | -- | -- | -- |
CNPJ | Preenchido | Não preenchido | Preenchido |
Nome | Preenchido | Preenchido | Inválido | 
Pós-condição | Cadastra entidade | Erro | Erro |

### Cenário 01

- Certifique-se que o sistema já está na tela inicial ->
- Tenha uma Entidade cadastrada ->
- Atualizar Entidade ->
- Verifique que todos os campos estão vazios -> 
- Preencha o campo Registro CNPJ : "11.222.333/11111-4" ->
- Preencha com o Nome : "Centro de treinamento de Muay-Thai Rodrigo Torres" ->
- Buscar ->
  
   selecione a entidade

- Preencha o campo Nome : "Escola de treinamento de Muay-Thai Rodrigo Torres" ->
- Preencha o campo CNPJ : "11.222.333/11111-4" ->
- Atualizar Dados ->
- Mensagem de confirmação de atualização de entidade
  

### Cenário 02

- Certifique-se que o sistema já está na tela inicial ->
- Tenha uma Entidade cadastrada ->
- Atualizar Entidade ->
- Verifique que todos os campos estão vazios -> 
- Preencha o campo Registro CNPJ : "11.222.333/11111-4" ->
- Preencha com o Nome : "Centro de treinamento de Muay-Thai Rodrigo Torres" ->
- Buscar ->
  
   selecione a entidade

- Preencha o campo Nome : "Escola de treinamento de Muay-Thai Rodrigo Torres" ->
- Preencha o campo CNPJ : "" ->
- Atualizar Dados ->
- Mensagem de erro informando que faltam dados obrigatórios

### Cenário 03

- Certifique-se que o sistema já está na tela inicial ->
- Tenha uma Entidade cadastrada ->
- Atualizar Entidade ->
- Verifique que todos os campos estão vazios -> 
- Preencha o campo Registro CNPJ : "11.222.333/11111-4" ->
- Preencha com o Nome : "Centro de treinamento de Muay-Thai Rodrigo Torres" ->
- Buscar ->
  
   selecione a entidade

- Preencha o campo Nome : "Escola de treinamento de $%Muay-Thai Ro%drigo Torres" ->
- Preencha o campo CNPJ : "11.222.333/11111-4" ->
- Atualizar Dados ->
- Mensagem de erro informando que existem dados incorretos

# Teste - Buscar Entidade


- Cenários:

     01 - Fluxo principal

     02 - Fluxo principal  

Cenário | 01 | 02 | 
-- | -- | -- | 
Nome | Preenchido | Preenchido |  
Pós-condição | Busca entidade | Erro |    

- Considerar como cadastrada apenas a Entidade Centro de treinamento de Muay-Thai Rodrigo Torres

### Cenário 01

- Certifique-se que o sistema já está na tela inicial ->
- Tenha uma Entidade cadastrada ->
- Buscar Entidade ->
- Verifique que todos os campos estão vazios -> 
- Preencha o campo Nome : "Centro de treinamento de Muay-Thai Rodrigo Torres" ->
- Buscar ->
- Mensagem de confirmação e lista de entidades procuradas

### Cenário 02

- Certifique-se que o sistema já está na tela inicial ->
- Tenha uma Entidade cadastrada ->
- Buscar Entidade ->
- Verifique que todos os campos estão vazios -> 
- Preencha o campo Nome : "Parque de treinamento de Muay-Thai" ->
- Buscar ->
- Mensagem de mensagem de erro informando que nenhuma entidade foi encontrada