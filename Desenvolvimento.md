## Como importar os dados?
- Faça o download do arquivo (Pode ser encontrado em recursos/DEINFO_AB_FEIRASLIVRES_2014.csv)
- A partir do diretório raiz, instale as dependências
```
pip install -r requirements.txt
```
- Rode o script de criação/população do banco de dados
```
python script.py
```

## Como executar a aplicação?
- A partir do diretório raiz, instale as dependências
```
pip install -r requirements.txt
```
- Rode a aplicação
```
python app.py
```
- A aplicação sobe por padrão em [localhost:5000](localhost:5000)

## Como executar os testes?
- A partir do diretório raiz, instale as dependências
```
pip install -r requirements.txt
```
- Rode os testes
```
python -m unittest discover
```

## Como verificar a cobertura?
- A partir do diretório raiz, instale as dependências
```
pip install -r requirements.txt
```
- Rode o coverage
```
coverage run --branch --omit=test/* -m unittest discover
coverage html -d relatorios/coverage
```
- Abra o o arquivo relatorios/coverage/index.html gerado e veja o relatório de cobertura dos testes

## Como alterar o banco de dados utilizado?
Em config.py você encontra as configurações básicas da aplicação.