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