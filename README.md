# calculadora

Uma pequena biblioteca de funções aritiméticas em Python, criada para praticar o fluxo de Pull Request no GitHub.

## Funções

- `somar(a, b)` — retorna a soma de dois números
- `subtrair(a, b)` — retorna a diferença entre dois números

## Instalação

Não há dependências externas. Basta clonar o repositório e importar o módulo:

```python
from calculadora import somar, subtrair

somar(2, 3)      # 5
subtrair(5, 2)   # 3
```

## Testes

Os testes usam o módulo `unittest` da biblioteca padrão. Para rodá-los:

```bash
python -m unittest discover
```
