# Modelagem de Dados: Sistema de Controle de Voo e Operações Aeroportuárias

Este repositório é dedicado aos meus estudos e projetos práticos de **Modelagem de Dados** na pós-graduação em TI. 

O objetivo é aplicar conceitos teóricos de bancos de dados em cenários reais do mercado de aviação, utilizando como base a minha experiência profissional em operações de pátio e coordenação de voos.

## Primeiro Desafio: Modelagem do RPE (Resumo de Passageiros Embarcados)

O primeiro módulo do projeto consiste em estruturar os dados estatísticos de embarque e desembarque de aeronaves (RPE). 
A partir de um documento real, os dados foram normalizados e divididos em três entidades principais para garantir a integridade e evitar a duplicidade de informações.
 
## Estrutura Lógica do Banco de Dados

### 1. Tabela: `Aeronave` (Dados cadastrais da frota)
* `Matricula_Anv` (PK - Texto): Prefixo único da aeronave (Ex: 'CS-TUS').
* `Tipo_Anv` (Texto): Modelo do equipamento (Ex: 'A339').
* `Empresa` (Texto): Companhia aérea operando o voo (Ex: 'TAP').

### 2. Tabela: `Voos` (Registro de movimentos de chegada/saída)
* `ID_Voo` (PK - Inteiro): Identificador numérico automático.
* `Numero_Voo` (Inteiro): O número do voo (Ex: '87' para chegada, '82' para saída).
* `Data_Voo` (Data): Data da operação ('AAAA-MM-DD').
* `Horario_Voo` (Hora): Horário do movimento.
* `Tipo_Operacao` (Texto): Define se é 'Embarque' ou 'Desembarque'.
* `Matricula_Anv` (FK - Texto): Chave que conecta com a tabela de Aeronaves.
* `Natureza_Voo` (Inteiro): Categoria da rota ('1 - Doméstico' / '2 - Internacional').
* `Tipo_Aeronave_Uso` (Inteiro): Finalidade do voo ('1 - PAX' / '2 - Carga' / '3 - Misto').

### 3. Tabela: `Movimentacao_RPE` (Métricas e estatísticas do voo)
* `ID_Movimentacao` (PK - Inteiro): Identificador automático.
* `ID_Voo` (FK - Inteiro): Conexão direta com a tabela de Voos.
* `Total_Passageiros` (Inteiro): Contagem geral de clientes a bordo.
* `Qtd_Infants` (Inteiro): Quantidade de bebês de colo.
* `Qtd_Deadhead` (Inteiro): Tripulantes extras se deslocando a serviço.
* `Conexao_Domestica` (Inteiro): Passageiros em conexão nacional.
* `Conexao_Internacional` (Inteiro): Passageiros em conexão internacional.
* `Bagagem_Internacional_KG` (Decimal): Peso total de bagagem internacional.
* `Bagagem_Domestica_KG` (Decimal): Peso total de bagagem doméstica.
* `Carga_KG` (Decimal): Peso total de carga de porão.
* `Correio_KG` (Decimal): Peso total de correio desembarcado/embarcado.

# Regras de Negócio Implementadas por Software (Queries)

Para otimizar o banco de dados, campos calculados como o **Total Sem Isentos** não são armazenados fisicamente. 
Eles são gerados em tempo real através da seguinte lógica algorítmica:

```sql
Total_Sem_Isentos = Total_Passageiros - (Qtd_Infants + Qtd_Deadhead + Conexao_Internacional)
