# CAMAAR
Sistema para avaliação de atividades acadêmicas remotas do CIC

# SPRINT 3
## Objetivo: Filtragem de dados dos relatórios do alunos

## Feature: Estruturação do banco de dados para devolver os dados sobre os relatórios dos alunos
- Para atender a nossa feature, o banco de dados foi estruturado da seguinte forma: 3 models foram criadas (avaliação, opções e respostas) e 3 controllers para criar os endpoints de cada objeto da aplicação. Dessa maneira, é possível consultar os dados na seguinte estrutura:

```json
	{
		"id": 1,
		"cclass_id": 1,
		"title": "Avaliacao 1",
		"created_at": "2022-05-05T13:58:08.879Z",
		"updated_at": "2022-05-05T13:58:08.879Z",
		"options": [
			{
				"id": 1,
				"description": "Qual nota de 1 a 5 você da para o seu semestre",
				"avaliation_id": 1,
				"created_at": "2022-05-05T13:58:52.070Z",
				"updated_at": "2022-05-05T13:58:52.070Z"
			},
		],
		"answers": [
			{
				"id": 1,
				"alternative_answer": 4,
				"member_id": 1,
				"option_id": 1,
				"created_at": "2022-05-05T21:30:11.116Z",
				"updated_at": "2022-05-05T21:30:11.116Z"
			},
		]
	}
```

## Feature: Execução de testes para verificar o funcionamento dos controllers e models do backend
- Foram criados arquivos para testes com a biblioteca rspec com objetivo de verificar o funcionamento das requisições e objetos do backend. Por fim, foi obtido os seguintes resultados no Simple COV:

```
All Files ( 96.7% covered at 1.4 hits/line )
34 files in total.
454 relevant lines, 439 lines covered and 15 lines missed. ( 96.7% )
```

        
Portanto, os testes cobriram acima de 90% de todos os arquivos da aplicação.

 	
## Feature: Geração de Gráficos das avaliações dos alunos

 - Nessa Feature, foi criada um página no frontend Vue com objetivo de exibir gráficos acerca das avaliações dos alunos. Os dados foram recuperados a partir dos endpoints do backend e exibidos no frontend utilizando os componentes padrões do Vue js e com auxilio do chart js para exibição dos gráficos em si.
	
