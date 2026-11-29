---
title: Tópico 7 - Polos, Zeros e Resposta em Frequência
---

# Tópico 7 - Polos, Zeros e Resposta em Frequência

---

## Resumo Conceitual
A distribuição espacial de **polos e zeros** no plano complexo $z$ estabelece a geometria fundamental que governa a resposta em frequência $H(e^{j\omega})$ de qualquer sistema discreto Linear e Invariante no Tempo (LTI). 

A avaliação da resposta em frequência equivale geometricamente a percorrer o **círculo unitário** ($z = e^{j\omega}$ para $\omega \in [0, 2\pi]$) e mensurar a variação dos vetores complexos que unem cada zero $z_m$ e polo $p_k$ ao ponto correspondente sobre a borda do círculo unitário.

### Regras de Interação Geométrica:
1. **Influência dos Zeros**: A proximidade de um zero $z_m$ ao círculo unitário reduz a magnitude $|H(e^{j\omega})|$ na frequência correspondente $\omega = \angle z_m$. Se o zero estiver posicionado exatamente sobre o círculo unitário ($|z_m| = 1$), a magnitude anula-se completamente ($|H(e^{j\omega})| = 0$), formando um **nulo de atenuação (*notch*)**.
2. **Influência dos Polos**: A proximidade de um polo $p_k$ ao círculo unitário eleva a magnitude $|H(e^{j\omega})|$ na frequência correspondente $\omega = \angle p_k$, atuando como um **pico de ressonância ou amplificação**.
3. **Efeito da Distância Radial ($r$)**: Quanto mais próximo o polo ou zero estiver da borda $|z| = 1$ (isto é, $r \to 1$), mais agudo e concentrado será o pico ou vale espectral.

---

## Formulação Matemática

### 1. Forma Fatorada da Função de Transferência
Expressando a função de transferência racional $H(z)$ em termos de seus zeros $z_m$ e polos $p_k$:
$$H(z) = K \cdot \frac{\prod_{m=1}^{M} (z - z_m)}{\prod_{k=1}^{N} (z - p_k)}$$

### 2. Avaliação de Magnitude sobre o Círculo Unitário
Substituindo $z = e^{j\omega}$:
$$|H(e^{j\omega})| = |K| \cdot \frac{\prod_{m=1}^{M} |e^{j\omega} - z_m|}{\prod_{k=1}^{N} |e^{j\omega} - p_k|} = |K| \cdot \frac{\prod \text{Distância geométrica aos Zeros}}{\prod \text{Distância geométrica aos Polos}}$$

### 3. Avaliação de Fase sobre o Círculo Unitário
$$\angle H(e^{j\omega}) = \arg(K) + \sum_{m=1}^{M} \angle(e^{j\omega} - z_m) - \sum_{k=1}^{N} \angle(e^{j\omega} - p_k)$$

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para correlacionar visualmente o posicionamento de polos e zeros no plano-$z$ com os gráficos de magnitude em decibéis.

:::: {include} ./simulacao/simulacao_polos_zeros_resposta_frequencia.ipynb
::::

No experimento, geraram-se os diagramas comparativos do plano-$z$ e espectro de magnitude (`grafico_polos_zeros_resposta_frequencia_efaz.png`) e a análise da variação do raio $r$ dos polos (`grafico_polos_zeros_efeito_raio.png`).

---

### Discussão dos Resultados

#### 1. Formação de Picos e Nulos Espectrais
- **Efeito do Polo em $r = 0.95, \omega = \pi/4$**: Como o polo reside próximo ao círculo unitário, o vetor do denominador atinge seu comprimento mínimo no ponto $\omega = 0,25\pi$, resultando em um pico de ressonância acentuado de $+20\text{ dB}$.
- **Efeito do Zero em $r = 0.95, \omega = 3\pi/4$**: A proximidade do zero encurta o vetor do numerador em $\omega = 0,75\pi$, produzindo um vale de atenuação profundo (*notch*) que supera $-25\text{ dB}$.

#### 2. Efeito do Módulo Radial ($r$) na Seletividade
Ao varrer o raio do polo entre $r = 0,70$, $r = 0,85$ e $r = 0,95$, observa-se que o aumento de $r$ em direção ao círculo unitário eleva o ganho de pico de $+5\text{ dB}$ para $+20\text{ dB}$ e reduz drasticamente a largura de banda de meia-potência, aumentando o fator de qualidade ($Q$) da ressonância.