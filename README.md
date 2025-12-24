# Alocador de Memória em Assembly (x86-64) — brk/sbrk

Este projeto implementa um **alocador de memória simples** (similar ao `malloc/free`) em **Assembly x86-64**, gerenciando o **heap do processo** por meio de chamadas de sistema `brk/sbrk` (syscall 12).  
A memória é organizada em **blocos** contendo um **cabeçalho** e uma **área de dados**. O alocador suporta:
- Inicialização e finalização do heap
- Alocação com **reuso de blocos livres**
- **Divisão de bloco (split)** quando sobra espaço
- Liberação com **junção de blocos adjacentes (merge/coalescing)**
- Impressão de um mapa visual do heap

---

## Conceitos principais do meuAlocador.s 

### 1) Responsabilidade de cada função (modularização)
- `iniciaAlocador`: configura o estado inicial do alocador (base do heap).
- `finalizaAlocador`: devolve toda a memória ao sistema (restaura o heap).
- `alocaMem`: aloca memória com reuso e expansão do heap se necessário.
- `liberaMem`: libera um bloco e tenta reduzir fragmentação juntando blocos livres.
- `imprimeMapa`: ferramenta de debug/visualização do estado do heap.

Essa separação facilita manutenção e testes: cada função tem um papel claro.

### 2) Estrutura de dados do heap (abstração)
O heap é uma sequência linear de blocos. Cada bloco possui:

**Cabeçalho (16 bytes):**
- `bloco[0]` (8 bytes): **status**
  - `1` = ocupado
  - `0` = livre
- `bloco[1]` (8 bytes): **tamanho** (em bytes) da área de dados

**Dados do usuário:**
- Começam em `bloco + 16`.

> O ponteiro retornado por `alocaMem` sempre aponta para o início da área de dados.

---

## Invariantes (regras que sempre devem ser verdade)
Estas regras ajudam a entender e validar o funcionamento:

1. Todo bloco tem exatamente **16 bytes de cabeçalho**.
2. O próximo bloco sempre começa em: **prox = bloco + 16 + bloco[1]**
3. `bloco[0]` só pode ser `0` (livre) ou `1` (ocupado).
4. O heap gerenciado vai de `original_brk` até o topo atual (`sbrk(0)`).
5. Após `liberaMem`, blocos livres adjacentes devem ser **mesclados** sempre que possível (reduz fragmentação).

---

## Como funciona cada rotina

### `iniciaAlocador`
- Chama `sbrk(0)` para obter o endereço atual do topo do heap.
- Salva esse valor em `original_brk`.
- Esse endereço passa a ser a “base” do alocador.

### `finalizaAlocador`
- Chama `brk(original_brk)` para restaurar o heap ao estado inicial.
- Efeito: **“desaloca tudo”** que o alocador pediu ao SO.

### `alocaMem(num_bytes)`
Fluxo simplificado:
1. **Varre o heap** em busca de um bloco livre com `tamanho >= num_bytes`.
2. Se encontrar:
- Marca como ocupado (`status = 1`).
- Se o bloco for grande o suficiente, faz **split**:
  - parte 1: ocupado com `num_bytes`
  - parte 2: novo bloco livre com o restante
3. Se não encontrar bloco adequado:
- **Expande o heap** em múltiplos de **4096 bytes** (tamanho de página).
- Cria um bloco ocupado no topo com `num_bytes`.
- Se sobrar espaço nessa expansão, cria um bloco livre logo após.

**Retorno:** ponteiro para `bloco + 16`.

> Observação: a estratégia de busca usada é uma varredura linear (estilo *first fit* em essência).  
> O custo tende a crescer conforme a heap aumenta.

### `liberaMem(ptr)`
1. Recebe o ponteiro para dados do usuário.
2. Encontra o cabeçalho do bloco correspondente e marca como livre (`status = 0`).
3. Faz uma varredura para **juntar blocos livres adjacentes (merge)**:
- Se um bloco livre é seguido por outro livre, somam-se:
  ```bash novo_tamanho = tamanho_atual + 16 + tamanho_proximo ```
- Isso reduz a fragmentação do heap.

### `imprimeMapa`
Percorre todos os blocos do heap e imprime um “desenho”:
- `################` (16 vezes `#`) para o **cabeçalho**
- depois:
- `+` repetido `tamanho` vezes se ocupado
- `-` repetido `tamanho` vezes se livre

Isso é útil para depuração: dá para visualizar split/merge acontecendo.

---

## Complexidade (noções básicas)
- `alocaMem`: busca linear → **O(n)** no número de blocos.
- `liberaMem`: varredura/merge linear → **O(n)**.
- `imprimeMapa`: percorre todos os blocos → **O(n + total_de_bytes_impressos)**.

---

## Limitações conhecidas (para estudo)
- Não há alinhamento fino (ex.: 8/16 bytes) garantido para `num_bytes`.
- Não há estrutura de “lista de livres” separada; a busca é sempre linear.
- A visualização pode imprimir muitos caracteres se os blocos forem grandes.
- É um alocador didático: o objetivo é entender conceitos (heap, cabeçalho, split/merge, fragmentação).

---

## Como rodar
Dentro da pasta do programa:
1. Compile tudo: ```bash make ```
2. Execute ```bash ./avalia```

---
## O arquivo meuAlocador3.c
Esse é um arquivo apenas que imita em linguagem c, o que esta sendo feito em linguagem assembly no arquivo *meuAlocador.s*.

## O arquivo avalia.c
É um arquivo que usa as funções criadas e compiladas do arquivo *meuAlocador.s*.
