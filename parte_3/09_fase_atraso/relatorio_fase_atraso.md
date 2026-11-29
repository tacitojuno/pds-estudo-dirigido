---
title: Tópico 9 - Fase e Atraso
---

# Tópico 9 - Fase e Atraso

---

## Resumo Conceitual
A **Resposta de Fase** $\phi(\omega) = \angle H(e^{j\omega})$ de um filtro digital descreve o deslocamento angular introduzido no sinal para cada frequência $\omega$. A variação da fase em relação à frequência determina se a forma de onda do sinal filtrado será preservada temporalmente ou sofrerá distorção.

### Classificação quanto à Resposta de Fase:
1. **Fase Linear ($\phi(\omega) = -\alpha \omega + \phi_0$)**:
   - O deslocamento angular é estritamente proporcional à frequência.
   - Garante que todas as componentes espectrais do sinal sofram exatamente o mesmo atraso de tempo temporal ($\alpha$ amostras).
   - **Preserva integralmente a forma de onda** (ausência de distorção de fase).
   - É uma propriedade exclusiva de filtros FIR simétricos ($h[n] = h[M-n]$) ou anti-simétricos.
2. **Fase Não Linear**:
   - Apresenta curvatura na resposta de fase (inclinação variável).
   - Frequências distintas sofrem atrasos temporais diferentes na saída.
   - **Introduz distorção de fase**, alterando o formato de onda de sinais complexos (como áudio, imagens e sinais biomédicos).
   - É característica inerente dos filtros IIR convencionais.

---

## Formulação Matemática

### 1. Resposta de Fase Desdobrada (*Unwrapped Phase*)
A resposta de fase complexa é calculada a partir dos polinômios da função de transferência $H(e^{j\omega}) = \frac{B(e^{j\omega})}{A(e^{j\omega})}$:
$$\phi(\omega) = \arctan\left(\frac{\text{Im}\{H(e^{j\omega})\}}{\text{Re}\{H(e^{j\omega})\}}\right)$$

O desdobramento da fase (*unwrapping*) elimina as descontinuidades artificiais de $\pm 2\pi$ decorrentes da função arco-tangente principal restrita ao intervalo $[-\pi, \pi]$.

### 2. Condição de Fase Linear para Filtros FIR
Para um filtro FIR de ordem $M$ com resposta ao impulso $h[n]$ de comprimento $M+1$:
$$h[n] = h[M-n] \implies \phi(\omega) = -\frac{M}{2} \omega$$

O atraso temporal puro introduzido no sinal é fixo em $n_0 = \frac{M}{2}$ amostras.

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para analisar e comparar as curvas de fase desdobrada (em radianos e graus) de um filtro FIR simétrico (Média Móvel de 5 pontos) e de um filtro IIR (Butterworth de 2ª ordem).

:::: {include} ./simulacao/simulacao_fase_atraso.ipynb
::::

No experimento, gerou-se o gráfico comparativo de resposta de fase desdobrada (`grafico_fase_atraso_comparacao.png`).

---

### Discussão dos Resultados

#### 1. Linearidade de Fase no Filtro FIR
A curva de fase do filtro FIR de Média Móvel exibe uma reta perfeitamente linear em toda a faixa de frequências. Essa propriedade comprova que o filtro introduz um atraso constante de $n_0 = \frac{5-1}{2} = 2$ amostras, garantindo que o sinal filtrado mantenha sua morfologia original sem dispersão temporal.

#### 2. Não Linearidade de Fase no Filtro IIR
A curva de fase do filtro IIR Butterworth apresenta uma acentuada curvatura na banda de transição. Essa variação de inclinação demonstra numericamente que frequências baixas e altas passam com defasagens temporais distintas, comprovando a presença de distorção de fase inerente às estruturas IIR.