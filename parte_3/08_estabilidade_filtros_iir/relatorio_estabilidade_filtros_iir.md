---
title: Tópico 8 - Estabilidade dos Filtros IIR
---

# Tópico 8 - Estabilidade dos Filtros IIR

---

## Resumo Conceitual
A **Estabilidade BIBO (Bounded-Input, Bounded-Output)** é a propriedade fundamental de um sistema discreto que garante que qualquer sinal de entrada limitado em amplitude produza uma resposta de saída também limitada em amplitude.

Em **Filtros IIR (Infinite Impulse Response)**, a presença de malhas de realimentação ($a_k \neq 0$) introduz polos em posições não nulas do plano complexo $z$ ($p_k \neq 0$). A localização dessas raízes do denominador determina diretamente o comportamento assintótico da resposta ao impulso $h[n]$ e a estabilidade do sistema.

### Critérios de Estabilidade no Plano-$z$:
1. **Sistema BIBO Estável**: Ocorre se e somente se **todos os polos estiverem estritamente no interior do Círculo Unitário** ($|p_k| < 1$ para todo $k$). Nesse regime, a resposta ao impulso decai assintoticamente a zero ($\lim_{n \to \infty} h[n] = 0$).
2. **Sistema Marginalmente Estável**: Ocorre quando existem polos simples situados exatamente **sobre o Círculo Unitário** ($|p_k| = 1$). A resposta ao impulso não decai nem diverge, mantendo oscilações de amplitude constante.
3. **Sistema Instável**: Ocorre quando **pelo menos um polo estiver posicionado no exterior do Círculo Unitário** ($|p_k| > 1$) ou houver polos múltiplos sobre a borda. A resposta ao impulso cresce exponencialmente ($\lim_{n \to \infty} |h[n]| = \infty$).

---

## Formulação Matemática

### 1. Resposta ao Impulso de um Filtro IIR de 1ª Ordem
Dada a função de transferência de 1ª ordem $H(z) = \frac{1}{1 - p z^{-1}} = \frac{z}{z - p}$:
$$h[n] = \mathcal{Z}^{-1}\{H(z)\} = p^n u[n]$$

### 2. Condição de Somabilidade Absoluta
A condição necessária e suficiente para estabilidade BIBO no tempo discreto é a somabilidade absoluta de $h[n]$:
$$S = \sum_{n=-\infty}^{\infty} |h[n]| < \infty$$

Aplicando a série geométrica para $h[n] = p^n u[n]$:
$$S = \sum_{n=0}^{\infty} |p|^n = \frac{1}{1 - |p|}$$

- A série converge para um valor finito $S < \infty$ se e somente se $|p| < 1$.
- Se $|p| \ge 1$, a soma diverge ($S = \infty$), violando a estabilidade BIBO.

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para comparar a evolução temporal da resposta ao impulso $h[n] = p^n u[n]$ sob quatro localizações de polos no plano-$z$: $p_1 = 0.5$, $p_2 = 0.9$, $p_3 = 0.99$ e $p_4 = 1.05$.

:::: {include} ./simulacao/simulacao_estabilidade_filtros_iir.ipynb
::::

No experimento, geraram-se os diagramas do plano-$z$ (`grafico_estabilidade_filtros_iir_plano_z.png`) e as curvas de resposta temporal ao impulso (`grafico_estabilidade_filtros_iir_impulso.png`).

---

### Discussão dos Resultados

#### 1. Relação entre Módulo do Polo e Velocidade de Decaimento
- **Polo $p = 0.5$**: Decai rapidamente a zero em poucas amostras, indicando um sistema fortemente amortecido com transiente muito curto.
- **Polos $p = 0.9$ e $p = 0.99$**: Permanecem estáveis por estarem dentro do círculo unitário ($|p| < 1$), porém, à medida que $p \to 1.0$, o tempo de acomodação do transiente cresce consideravelmente. Para $p = 0.99$, a constante de tempo é longa, exigindo centenas de amostras para zerar.

#### 2. Efeito da Instabilidade ($p = 1.05$)
A simulação computacional confirma que o polo em $p = 1.05$ ($|p| > 1.0$) provoca a divergência exponencial do sinal ($h[20] = 1.05^{20} \approx 2.65$). Em sistemas reais implemetados em DSPs ou microcontroladores, esse comportamento causaria saturação instantânea de registradores de memória ou estouro de escala (*overflow*).