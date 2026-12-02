
## Part 1: “Hello World” (Saída de Dados)

Para entender a fundo como a saída de dados funciona, primeiro precisamos dar um passo atrás e compreender o que são os dados em si dentro do universo da programação.

#### 

<table>
  <tr>
    <td>
      <h4>🧠 O que são dados?</h4>
      <p>De forma simples, <b>dados são a matéria-prima da computação</b>. Eles são valores brutos, fatos isolados, números ou textos que, sozinhos, não têm um significado completo, mas que o computador armazena e manipula para gerar algo útil.
      <p>Pense nos dados como os ingredientes de uma receita:</p>
      <ul>
        <li>O número <code>26</code> isolado é apenas um dado numérico.</li>
        <li>O texto <code>"Ana"</code> isolado é apenas um dado textual.</li>
        <li>Quando o programa processa e junta esses dados em um contexto: <b>"A usuária Ana tem 26 anos"</b>, nós transformamos dados em <b>informação.</b></li>
      </ul>
      <p>Em Python, esses dados assumem formas específicas chamadas "tipos de dados" (como os textos <code>str</code> e os números <code>int</code> que você estudou nas anotações de tipagem).</p>
      </td>
  </tr>
</table>

### 🏷️ Tipos de dados

Como vimos antes, os dados são os blocos de construção do seu programa. No entanto, para o Python saber o que ele pode ou não fazer com um dado, ele os organiza em **Tipos**.

#### 📦 Tipos Primitivos

No mundo da programação, eles são chamados de "primitivos" porque são os dados mais básicos e puros que existem na linguagem.

<table>
  <tr>
    <td>
      <h5>🔢 int (Integer / Inteiro)</h5>
      <p>O tipo <code>int</code> é o mais puro representante dos números inteiros no Python. Ele é usado sempre que você precisa contar coisas discretas, como a quantidade de produtos no carrinho, o ano atual, idades ou contador de loops.</p>
      <p><b>Exemplos de valores do tipo <code>int</code>:</b></p>
      <p><code>10</code> <code>1234</code> <code>0</code> <code>-1234</code></p>
      <p><b>Curiosidades:</b></p>
      <p><b>Sem limite de tamanho:</b> Em muitas linguagens (como Java ou C), um número inteiro tem um limite de tamanho (32 ou 64 bits). No Python 3, o <code>int</code> possui precisão arbitrária. Isso significa que o único limite para o tamanho do número é a memória disponível no seu computador. Você pode calcular números astronômicos sem quebrar o programa.</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td>
      <h5>📐 float (Floating Point / Ponto Flutuante)</h5>
      <p>O tipo <code>float</code> é o tipo de dado usado para representar <b>números reais</b>, ou seja, números que possuem casas decimais (partes fracionárias). Você vai usá-lo sempre que precisar de precisão: preços de produtos, peso, altura, médias escolares ou coordenadas geográficas.</p>
      <p><b>Exemplos de valores do tipo <code>float</code>:</b></p>
      <p><code>3.14</code> <code>-1234.0</code> <code>0.333</code> <code>-9999.99</code></p>
      <p><b>Curiosidades:</b></p>
      <p><b>A Imprecisão do Ponto Flutuante:</b> Diferente do <code>int</code>, que tem precisão infinita no Python, o <code>float</code> tem uma limitação física porque segue um padrão internacional chamado IEEE 754.</p>
      <p>Os computadores calculam tudo em binário (0 e 1). Representar frações exatas em binário é incrivelmente difícil (assim como tentar dividir 1 por 3 na matemática gera uma dízima periódica: 0,33333...). Por causa disso, o Python (e quase todas as linguagens de programação do mundo) pode apresentar pequenas "sobras" de precisão.</p>
      <p><b>Ou seja em uma conta de:</b></p>

```python
0.2 + 0.1
```

<p><b>O resultado pode ser:</b></p>

```python
0.30000000000000004
```

</td>
  </tr>
</table>

<table>
  <tr>
    <td>
      <h5>🧵 str (String / Cadeia de Caracteres)</h5>
      <p>O tipo <code>str</code> é o tipo de dado usado para representar textos no Python. Seja uma única letra, uma palavra, uma frase inteira, um parágrafo ou até mesmo um código HTML completo: se é texto, o Python trata como <code>str</code>.</p>
      <p><b>Exemplos de valores do tipo <code>str</code>:</b></p>
      <p><code>"Python"</code> <code>""</code> <code>"209"</code> <code>"ol_ 4"</code></p>
      <p><b>Curiosidades:</b></p>
      <p><b>Liberdade de Aspas:</b> Você pode criar strings usando aspas simples (<code>'texto'</code>) ou aspas duplas (<code>"texto"</code>). O único requisito é fechar com o mesmo tipo de aspa que abriu.</p>
      <hr>
      <p><b>Strings de Múltiplas Linhas:</b> Se precisar criar um texto com quebras de linha (como um poema ou uma mensagem longa), você pode usar três aspas (simples ou duplas):</p>
      
```python
poema = """
Linha um do texto
Linha dois do texto
Linha três
"""
```

  </tr>
</table>

<table>
  <tr>
    <td>
      <h5>🎭 bool (Boolean / Booleano)</h5>
      <p>O tipo <code>bool</code> é o tipo de dado mais simples e, ao mesmo mesmo tempo, um dos mais poderosos do Python. Ele representa a lógica binária pura e só pode assumir dois valores possíveis: <b>Verdadeiro</b> ou <b>Falso</b>.</p>
      <p><b>Exemplos de valores do tipo <code>bool</code>:</b></p>
      <p><code>True</code> <code>False</code></p>
      <p><b>Curiosidades:</b></p>
      <p><b>Por baixo dos panos, Booleanos são Inteiros:</b> No Python, o tipo <code>bool</code> é, na verdade, uma "subclasse" do tipo int. Isso significa que, deterministicamente, o Python enxerga o <code>True</code> como o número <code>1</code> e o <code>False</code> como o número <code>0</code>.</p>
      <hr>
      <p><b>"Truthy" e "Falsy”:</b> Em Python, <b>qualquer objeto</b> de qualquer outro tipo (seja um texto, um número ou uma lista) pode ser avaliado como "Verdadeiro" ou "Falso" quando colocado em um contexto lógico.</p>
      <p><b>Valores Falsy (tudo o que representa "vazio" ou "zero"):</b></p>
      <ul>
        <li><code>0</code> ou <code>0.0</code></li>
        <li><code>""</code> (String vazia)</li>
        <li><code>[]</code> (Lista vazia)</li>
        <li><code>None</code> (Ausência de valor)</li>
      </ul>
      <p><b>Valores Truthy (tudo o que tem conteúdo):</b></p>
      <ul>
        <li>Qualquer número diferente de zero (<code>1</code>, <code>5</code>, <code>0.1</code>)</li>
        <li>Qualquer texto com conteúdo (<code>"A"</code>, <code>" "</code>, <code>"False"</code>)</li>
      </ul>
    </td>
  </tr>
</table>

---

#### 📥 Tipos Compostos

Se os tipos primitivos são variáveis solitárias que guardam apenas um valor por vez, os Tipos Compostos (também chamados de Coleções, Estruturas de Dados ou Containers) são os verdadeiros organizadores do Python.

Eles servem para agrupar múltiplos valores (que podem ser do mesmo tipo ou de tipos completamente diferentes) sob o nome de uma única variável.

---

#### ✨ Tipos Especiais

<table>
  <tr>
    <td>
      <h5>🕳️ None (NoneType)</h5>
      <p>O tipo <code>None</code> é uma entidade única no Python. Ele serve para representar a ausência completa de valor ou o "vazio". Se você já ouviu falar ou programou em linguagens como JavaScript, Java ou C, o <code>None</code> é o equivalente exato ao <code>null</code>.</p>
    </td>
  </tr>
</table>


