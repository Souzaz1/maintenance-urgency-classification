# Triagem de pedidos de manutenção

## Inteligência Artificial 
Universidade da Beira Interior | 2026/2027

---

**Gabriel Pereira de Souza (59119)**<br>
**Jorge Altamirano (55456)**<br>
**Filênia Maria Francisco Fernandes (55471)**

---
### Objetivo

O projeto compara três famílias de classificadores para identificar pedidos
que exigem intervenção no próprio dia. O critério de seleção é o custo médio
na validação. Uma urgência não detetada tem o custo de quatro falsos alertas.

---
#### 1. Organização dos ficheiros

Extraia o ZIP mantendo a estrutura das pastas. Na pasta principal encontram-se
os seguintes ficheiros e a subpasta dados/.

```text
├── projeto_final.ipynb     # Código, comentários, gráficos e resultados
├── Relatorio_IA.pdf        # Metodologia, resultados e discussão
├── README.txt              # Instruções de execução
├── requirements.txt        # Versões das bibliotecas de Python
├── rotulos_teste.csv       # Classificações reais dos 600 pedidos de teste
└── dados/
    ├── treino.csv          # 1 800 pedidos para exploração e treino
    ├── validacao.csv       # 600 pedidos para escolha do modelo e do limiar
    └── teste.csv           # 600 pedidos para avaliação final, sem a coluna urgente
```

Mantenha `rotulos_teste.csv` ao lado do notebook. Na secção 10.2, o código
associa os rótulos às previsões através de id_pedido. A inclusão desses
rótulos em `dados/teste.csv` alteraria as colunas esperadas pelo notebook.

---
#### 2. Instalação

O ambiente de referência usa Python 3.12.16 e as versões indicadas em
requirements.txt. Abra um terminal na pasta que contém `projeto_final.ipynb`.
Crie e ative um ambiente virtual com os comandos do seu sistema.

**Windows (Prompt de Comando)**


```cmd
py -3.12 -m venv .venv
.venv\Scripts\activate.bat
set OPENBLAS_NUM_THREADS=1
set OMP_NUM_THREADS=1
```

**Windows (PowerShell)**

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
$env:OPENBLAS_NUM_THREADS="1"
$env:OMP_NUM_THREADS="1"
```

**Linux ou macOS**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
export OPENBLAS_NUM_THREADS=1
export OMP_NUM_THREADS=1
```

Os dois limites de execução em paralelo reproduzem as condições usadas na
verificação. No mesmo terminal, instale as bibliotecas e abra o JupyterLab.

```console
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab
```

---
#### 3. Execução

  - Abra `projeto_final.ipynb` no JupyterLab.
  - Selecione o kernel de Python do ambiente criado.
  - No menu Kernel, escolha «Restart Kernel and Run All Cells».
  - Aguarde a conclusão da secção 10 e confira os resultados abaixo.

O notebook treina os modelos de raiz com a semente 42. A configuração M2
atingiu o limite de 1 000 iterações na execução de referência. O notebook
regista o aviso de convergência e prossegue com a avaliação.

---
#### 4. Resultados de referência

As sete configurações e os cinco limiares produzem 35 combinações na
validação. A árvore A1, com profundidade máxima 3 e limiar 0,20, obteve o
menor custo médio. O ajuste final usa os 2 400 pedidos de treino e validação,
mantendo o limiar escolhido. O código gera as 600 previsões de teste antes
de consultar os respetivos rótulos.

| Conjunto  | TN  | FP  | FN  | TP  | Custo médio |
| :-------- | :-: | :-: | :-: | :-: | :---------: |
| Validação | 254 | 199 | 35  | 112 |    0,565    |
| Teste     | 254 | 199 | 31  | 116 |    0,538    |

No teste, o custo médio é (4 × 31 + 199) / 600 = 323 / 600, ou cerca de
0,538 unidades por pedido.
