# Sistema-de-Cadastro de pacientes
Um sistema de cadastro desenvolvido como parte do Projeto Integrado ADS

É um programa em Python que implementa um sistema simples de cadastro e consulta de pacientes. Ele utiliza listas e dicionários como estruturas de dados, conforme requisitado, e apresenta um menu interativo que funciona em loop até que o usuário selecione a opção de saída. O código foi estruturado com funções modulares para facilitar a manutenção e a leitura.

# Funcionalidades:

O programa foi estruturado em funções distintas para melhor organização:

•	cadastrar_paciente(): realiza a entrada de dados com validação da idade, garantindo que apenas valores inteiros entre 0 e 150 sejam aceitos, prevenindo erros de execução.

•	ver_estatisticas(): percorre a lista de pacientes utilizando funções nativas do Python (sum, min, max) para calcular o total de pacientes, a média de idades e identificar o mais novo e o mais velho.

•	buscar_paciente(): implementa busca parcial e insensível a maiúsculas/minúsculas por meio de list comprehension com o operador in.

•	listar_pacientes(): exibe os dados em formato tabular utilizando alinhamento por f-strings.

•	menu(): centraliza o controle de fluxo do programa em um loop while True, encerrando apenas quando o usuário seleciona a opção 5.
