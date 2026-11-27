 Gerenciador de Contatos — CRUD

`Sobre o projeto`

Aplicação desenvolvida em Python e executada diretamente no terminal. Seu objetivo é permitir o gerenciamento de contatos por meio das operações de criação, consulta, atualização e exclusão de registros.

O projeto utiliza estruturas de dados e recursos da linguagem Python para organizar e manipular as informações de maneira dinâmica.

`Funcionalidades`

Visualizar contatos: apresenta todos os registros cadastrados e suas respectivas informações.

Adicionar contato: permite cadastrar um novo contato com nome, e-mail, endereço ou número de telefone.

Atualizar informações: modifica dados existentes ou adiciona novas informações a um contato.

Remover contato: exclui registros a partir do nome informado.

Sair: encerra a execução do programa.

`Organização dos dados`

O armazenamento é estruturado por meio de um dicionário principal chamado contacts, que contém uma lista denominada contatos.

Cada elemento da lista representa um contato individual, armazenado em um dicionário próprio. Essa organização permite associar diferentes informações a cada pessoa, utilizando pares de chave e valor.

`Lógica de funcionamento`

O programa utiliza um laço while para manter o menu principal em execução até que o usuário escolha sair. A estrutura match/case direciona o fluxo conforme a opção selecionada.

As operações de consulta, atualização e exclusão utilizam estruturas de repetição para percorrer a lista e localizar os contatos desejados. Já as estruturas condicionais verificam as entradas e determinam as ações executadas.

`Conceitos e recursos utilizados`

Estruturas de dados: listas, dicionários e dicionários aninhados.

Estruturas de repetição: while e for.

Estruturas condicionais: if, elif, else e match/case.

Manipulação de dados: inserção, consulta, atualização e remoção de elementos.

Métodos de strings: .strip(), .capitalize() e .isdigit().

Métodos de coleções: .append(), .items() e len().

`Objetivo de aprendizagem`

Aplicar conceitos fundamentais de lógica de programação e estruturas de dados na construção de uma aplicação funcional, desenvolvendo habilidades de organização, manipulação de informações e resolução de problemas.

Linguagem: Python 3
Execução: Terminal
Categoria: CRUD — Gerenciador de Contatos
Autor: Luis Felipe Everton Pinheiro Lopes
