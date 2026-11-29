---
title: Tópico 13 - Comparação de Métodos de Projeto
---

# Tópico 13 - Comparação de Métodos de Projeto de Filtros

---

## Resumo Conceitual
A escolha da metodologia de projeto de um filtro digital para atender a uma determinada especificação de engenharia envolve um compromisso direto entre **seletividade espectral**, **preservação de fase**, **estabilidade** e **custo computacional**.

A partir de uma mesma especificação de filtragem passa-baixas ($f_s = 1000\text{ Hz}$, $f_c = 150\text{ Hz}$), comparam-se três abordagens representativas:
1. **Filtro FIR pelo Método das Janelas (Janela Hamming)**:
   - Projeto baseado no truncamento da resposta ao impulso ideal $h_d[n]$.
   - Garantia de **fase estritamente linear** e atraso de grupo constante $\tau_g = \frac{N}{2}$.
   - Exige uma ordem elevada ($N = 50$) para atingir atenuação profunda na banda de rejeição.
2. **Filtro IIR pela Aproximação Butterworth**:
   - Resposta de magnitude maximamente plana na banda passante e de rejeição, sem oscilações (*ripples*).
   - Requer ordem baixa ($N = 4$) com poucos coeficientes, reduzindo o custo computacional por amostra.
   - Apresenta resposta de fase não linear e atraso de grupo variável.
3. **Filtro IIR pela Aproximação Chebyshev Tipo I**:
   - Incorpora oscilações equiripple ($1\text{ dB}$) na banda passante em troca de uma transição mais abrupta do que o Butterworth para a mesma ordem $N = 4$.
   - Alta eficiência de atenuação com fase não linear.

---

## Formulação Matemática

### 1. Comparação de Complexidade Operacional
Para processar cada amostra de entrada $x[n]$:
- **FIR (Ordem $M = 50$)**:
  $$y[n] = \sum_{k=0}^{50} b_k x[n-k] \implies 51 \text{ multiplicações e } 50 \text{ somas por amostra}$$
- **IIR (Ordem $N = 4$)**:
  $$y[n] = \sum_{k=0}^{4} b_k x[n-k] - \sum_{k=1}^{4} a_k y[n-k] \implies 9 \text{ multiplicações e } 8 \text{ somas por amostra}$$

A estrutura IIR reduz o número de operações aritméticas em aproximadamente $82\%$ em relação ao FIR equivalente.

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para implementar e comparar quantitativamente os três filtros sob as mesmas condições operacionais.

:::: {include} ./simulacao/simulacao_comparacao_metodos_projeto.ipynb
::::

No experimento, geraram-se as curvas de magnitude em dB e o atraso de grupo $\tau_g(\omega)$ sobrepostos (`grafico_comparacao_metodos_projeto.png`).

---

### Discussão dos Resultados

#### 1. Resposta de Magnitude e Seletividade
O filtro IIR Chebyshev Tipo I de 4ª ordem apresentou a maior seletividade na transição em torno de $150\text{ Hz}$, seguido pelo IIR Butterworth de 4ª ordem. O filtro FIR de ordem 50 (Janela Hamming) atingiu atenuação inferior a $-40\text{ dB}$ na banda de rejeição, porém exigiu 51 coeficientes para obter essa seletividade.

#### 2. Comportamento do Atraso de Grupo ($\tau_g$)
- **FIR Hamming**: Manteve $\tau_g = 25\text{ amostras}$ estritamente constante em toda a faixa espectral, confirmando a ausência de distorção de fase.
- **IIR Butterworth e Chebyshev I**: Exibiram variação no atraso de grupo ($\tau_g$ flutuando entre $2,5$ e $5,5$ amostras), demonstrando a ocorrência de dispersão temporal.

#### 3. Critério de Decisão para Engenharia
- **Aplicações de Áudio / Sinal Biomédico**: O **FIR Hamming** é recomendado quando a forma temporal da onda não pode ser distorcida.
- **Sistemas Embarcados de Baixo Custo / Tempo Real**: O **IIR Butterworth ou Chebyshev I** é a solução ideal para microcontroladores devido à redução drástica do uso de CPU.