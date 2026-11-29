---
title: Tópico 4 - Filtros FIR
---

# Tópico 4 - Filtros FIR

---

## Resumo Conceitual
Os **Filtros FIR (Finite Impulse Response)** são sistemas discretos LTI caracterizados por possuírem uma resposta ao impulso de duração finita, isto é, $h[n] = 0$ para todo $n < 0$ e $n \ge M$, em que $M$ é a ordem do filtro. 

A estrutura de um filtro FIR é **não recursiva** (sem malha de realimentação), o que significa que cada amostra da saída $y[n]$ depende exclusivamente das amostras presentes e passadas da entrada $x[n]$.

### Principais Características dos Filtros FIR:
1. **Estabilidade Incondicional**: Como não há realimentação, a função de transferência possui apenas polos localizados na origem $z = 0$. Portanto, o sistema é intrinsecamente BIBO estável, independentemente dos valores dos coeficientes.
2. **Fase Linear Estrita**: Podem ser projetados para apresentar resposta de fase perfeitamente linear mediante a imposição de simetria ou assimetria nos coeficientes ($h[n] = \pm h[M-n]$), eliminando a distorção de fase.
3. **Custo Computacional Elevado**: Para atingir transições espectrais abruptas (alta seletividade), o filtro FIR geralmente requer uma ordem $M$ significativamente maior do que um filtro IIR equivalente.

---

## Formulação Matemática

### 1. Equação de Diferenças e Resposta ao Impulso
A equação de diferenças de um filtro FIR de ordem $M$ (com $M+1$ coeficientes) é dada por:
$$y[n] = \sum_{k=0}^{M} b_k x[n-k] = b_0 x[n] + b_1 x[n-1] + \dots + b_M x[n-M]$$

Aplicando a entrada impulso unitário $x[n] = \delta[n]$, obtém-se diretamente a resposta ao impulso:
$$h[n] = \begin{cases} b_n, & 0 \le n \le M \\ 0, & \text{caso contrário} \end{cases}$$

### 2. Função de Transferência no Domínio-z
Applying the Transformada-Z à equação de diferenças:
$$H(z) = \sum_{k=0}^{M} b_k z^{-k} = b_0 + b_1 z^{-1} + \dots + b_M z^{-M} = \frac{\sum_{k=0}^{M} b_k z^{M-k}}{z^M}$$

A equação demonstra que $H(z)$ possui $M$ polos fixos na origem ($z = 0$) e $M$ zeros determinados pelas raízes do numerador.

### 3. Filtro de Média Móvel de Comprimento $M$
O filtro de média móvel é o caso particular em que todos os coeficientes são iguais: $b_k = \frac{1}{M}$.
$$H(z) = \frac{1}{M} \sum_{k=0}^{M-1} z^{-k} = \frac{1 - z^{-M}}{M (1 - z^{-1})}$$

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para analisar o diagrama de polos e zeros e a resposta em frequência de um filtro de média móvel com $M = 3$, comparando-a com comprimentos maiores ($M = 7$ e $M = 15$).

:::: {include} ./simulacao/simulacao_filtros_fir.ipynb
::::

No experimento, geraram-se os mapas de polos e zeros no plano-$z$ (`grafico_filtros_fir_m3.png`) e as curvas comparativas de magnitude em decibéis (`grafico_filtros_fir_comparacao_M.png`).

---

### Discussão dos Resultados

#### 1. Localização dos Polos e Zeros
No diagrama do plano complexo $z$, confirma-se que todos os polos do filtro FIR situam-se concentrados na origem ($z = 0$), longe da borda do círculo unitário ($|z|=1$), o que garante imunidade total à instabilidade. Os zeros distribuem-se de forma simétrica ao longo do plano, produzindo os nulos de atenuação no espectro.

#### 2. Efeito da Ordem $M$ na Resposta em Frequência
Ao aumentar o comprimento da média móvel de $M = 3$ para $M = 15$:
- A **frequência de corte ($-3\text{ dB}$)** desloca-se para a esquerda, estreitando a banda passante e atuando de forma mais agressiva na atenuação de frequências intermediárias e altas.
- O **número de nulos (zeros)** na resposta em frequência aumenta ($M-1$ zeros), elevando a capacidade do filtro de cancelar componentes harmônicas específicas.
- O nível do primeiro lóbulo lateral permanece estabilizado em $-13,3\text{ dB}$, evidenciando a limitação da janela retangular implícita e a necessidade de técnicas avançadas de janelamento (como Hann ou Hamming) para projetos profissionais.