---
title: Tópico 5 - Filtros IIR
---

# Tópico 5 - Filtros IIR

---

## Resumo Conceitual
Os **Filtros IIR (Infinite Impulse Response)** são sistemas discretos LTI caracterizados por possuírem uma resposta ao impulso de duração teoricamente infinita. Essa característica decorre da presença de **realimentação (estrutura recursiva)**, onde o cálculo da saída atual $y[n]$ utiliza valores passados da própria saída ($y[n-k]$).

### Principais Características dos Filtros IIR:
1. **Estrutura Recursiva**: Incorpora realimentação de saídas anteriores, permitindo armazenar memória dinâmica no sistema.
2. **Presença de Polos Fora da Origem**: A função de transferência $H(z)$ possui polos $p_k \neq 0$. A estabilidade BIBO do filtro depende estritamente da localização desses polos no plano complexo $z$, exigindo que todos os polos estejam contidos dentro do círculo unitário ($|p_k| < 1$).
3. **Elevada Eficiência Computacional**: Para uma mesma especificação de seletividade e atenuação em magnitude, um filtro IIR exige uma ordem $N$ significativamente menor (menos coeficientes) do que um filtro FIR equivalente.
4. **Fase Não Linear**: Apresenta resposta de fase não linear em relação à frequência, o que introduz variações no atraso de grupo e pode causar distorção de fase na forma de onda.

---

## Formulação Matemática

### 1. Equação de Diferenças Geral
A relação entre a entrada $x[n]$ e a saída $y[n]$ de um filtro IIR de ordem $N$ é expressa pela equação de diferenças linear com coeficientes constantes:
$$y[n] = \sum_{k=0}^{M} b_k x[n-k] - \sum_{k=1}^{N} a_k y[n-k]$$

### 2. Função de Transferência no Domínio-z
Aplicando a Transformada-Z com condições iniciais nulas:
$$Y(z) + \sum_{k=1}^{N} a_k z^{-k} Y(z) = \sum_{k=0}^{M} b_k z^{-k} X(z)$$

Isolando a razão $H(z) = \frac{Y(z)}{X(z)}$:
$$H(z) = \frac{\sum_{k=0}^{M} b_k z^{-k}}{1 + \sum_{k=1}^{N} a_k z^{-k}} = \frac{b_0 + b_1 z^{-1} + \dots + b_M z^{-M}}{1 + a_1 z^{-1} + \dots + a_N z^{-N}}$$

Fatorando em termos de polos ($p_k$) e zeros ($z_m$):
$$H(z) = g_0 \cdot \frac{\prod_{m=1}^{M} (z - z_m)}{\prod_{k=1}^{N} (z - p_k)}$$

### 3. Filtro Passa-Baixas IIR Exponencial de 1ª Ordem
Para um filtro IIR simples de 1ª ordem com coeficiente de atenuação $\alpha \in (0, 1)$:
$$y[n] = (1 - \alpha) x[n] + \alpha y[n-1] \implies H(z) = \frac{1 - \alpha}{1 - \alpha z^{-1}} = \frac{(1 - \alpha) z}{z - \alpha}$$

- **Polo**: $p_1 = \alpha$ (localizado no eixo real positivo).
- **Resposta ao Impulso**: $h[n] = (1 - \alpha) \cdot \alpha^n u[n]$ (decaimento exponencial infinito).

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para analisar a resposta ao impulso $h[n]$, o mapa de polos e zeros e as curvas de magnitude e fase de um filtro IIR passa-baixas de 1ª ordem com $\alpha = 0,8$.

:::: {include} ./simulacao/simulacao_filtros_iir.ipynb
::::

No experimento, geraram-se as respostas temporais e o diagrama de polos no plano-$z$ (`grafico_filtros_iir_impulso_plano_z.png`) e as curvas de magnitude em decibéis e fase (`grafico_filtros_iir_magnitude_fase.png`).

---

### Discussão dos Resultados

#### 1. Resposta ao Impulso de Duração Infinita
A simulação computacional comprova que a resposta ao impulso $h[n] = 0,2 \cdot (0,8)^n$ decai suavemente conforme um envelope exponencial. Devido ao termo de realimentação $0,8 y[n-1]$, $h[n]$ estende-se teoricamente ao infinito sem zerar de forma abrupta, diferindo fundamentalmente do comportamento dos filtros FIR.

#### 2. Análise de Estabilidade e Resposta em Frequência
- **Estabilidade**: O polo em $z = 0,8$ possui módulo $|p| = 0,8 < 1,0$, o que garante a estabilidade BIBO do sistema e o decaimento assintótico do transiente.
- **Magnitude**: O filtro apresenta ganho unitário ($0\text{ dB}$) em DC ($\omega = 0$) e atenuação progressiva para frequências mais altas, confirmando sua ação passa-baixas.
- **Fase**: A curva de fase apresenta uma variação curvilínea não linear com a frequência, evidenciando o atraso de fase variável inerente aos filtros IIR.