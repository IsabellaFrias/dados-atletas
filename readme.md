# Projeto: Gerenciamento de Dados de Atletas
Este projeto implementa uma classe Atleta em JavaScript para armazenar e processar dados de competidores de ginástica artística, com base nas especificações de um desafio de programação.

## Descrição
A classe Atleta é inicializada com o nome, idade, peso, altura e um array de cinco notas. A partir desses dados, ela é capaz de calcular e retornar:
1.  A Categoria do atleta (Infantil, Juvenil, Intermediário, Adulto).
2.  O IMC (Índice de Massa Corporal) do atleta.
3.  A Média Válida das notas, descartando a nota mais alta e a mais baixa.

### Métodos da Classe
A classe Atleta possui os seguintes métodos públicos:

obtemNomeAtleta(): Retorna o nome.
obtemIdadeAtleta(): Retorna a idade.
obtemPesoAtleta(): Retorna o peso.
obtemAltura(): Retorna a altura.
obtemNotasAtleta(): Retorna o array de notas.
obtemCategoria(): Retorna a categoria (string).
obtemIMC(): Retorna o IMC (número).
obtemMediaValida(): Retorna a média válida das notas (número).

#### Como Executar
Para executar este projeto, você precisará ter o [Node.js](https://nodejs.org/) instalado em sua máquina.

1.  Clone este repositório (ou apenas baixe o arquivo `dados-atletas.js`).
2.  Abra seu terminal ou prompt de comando.
3.  Navegue até a pasta onde o arquivo `dados-atletas.js` está localizado.
4.  Execute o seguinte comando:

##### Saída Esperada

Nome: Cesar Abascal
Idade: 30
Peso: 80
Altura: 1.7
Notas: 10,9.34,8.42,10,7.88
Categoria: Adulto
IMC: 27.68166089965398
Média válida: 9.253333333333334