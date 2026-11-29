---
title: Tópico 10 - Atraso de Grupo
---

# Tópico 10 - Atraso de Grupo

---

## Resumo Conceitual
O **Atraso de Grupo (Group Delay)**, representado por $\tau_g(\omega)$, é a grandeza que quantifica a defasagem temporal (em número de amostras ou segundos) sofrida pela envoltória de um grupo de frequências ou pacote de ondas ao atravessar um filtro digital.

Matematicamente, o atraso de grupo corresponde ao oposto da derivada da resposta de fase desdobrada $\phi(\omega)$ em relação à frequência angular $\omega$:
$$\tau_g(\omega) = -\frac{d\phi(\omega)}{d\omega} = -\frac{d}{d\omega} \angle H(e^{j\omega})$$

### Relevância Prática do Atraso de Grupo:
1. **Atraso de Grupo Constante ($\tau_g(\omega) = \text{constante}$)**:
   - Todas as componentes espectrais do sinal são deslocadas rigorosamente pelo mesmo intervalo de tempo.
   - **Garante a integridade da envoltória temporal**, evitando dispersão e distorção morfométrica na saída.
   - É alcançado exclusivamente em filtros FIR simétricos ou anti-simétricos.
2. **Atraso de Grupo Variável ($\tau_g(\omega) \neq \text{constante}$)**:
   - Diferentes frequências sofrem atrasos temporais distintos.
   - **Causa dispersão da envoltória**, alterando a forma de onda de sinais transientes (como pulsos de radar, rajadas de dados modais e complexos QRS em eletrocardiogramas).
   - Ocorre em filtros IIR devido à dependência dos polos recursivos.

---

## Formulação Matemática

### 1. Definição Analítica
Se a resposta de fase desdobrada é expressa por $\phi(\omega) = \angle H(e^{j\omega})$, o atraso de grupo em amostras é dado por:
$$\tau_g(\omega) = -\frac{d\phi(\omega)}{d\omega}$$

Em termos da função de transferência $H(z)$:
$$\tau_g(e^{j\omega}) = \text{Re}\left\{ \frac{-\frac{d H(z)}{dz} \cdot z}{H(z)} \right\}_{z = e^{j\omega}}$$

### 2. Atraso de Grupo em Filtros FIR de Fase Linear
Para um filtro FIR simétrico de ordem $M$ com $M+1$ coeficientes:
$$h[n] = h[M-n] \implies \phi(\omega) = -\frac{M}{2} \omega \implies \tau_g(\omega) = -\frac{d}{d\omega} \left(-\frac{M}{2} \omega\right) = \frac{M}{2}$$

O atraso de grupo é perfeitamente plano e independente da frequência $\omega$, assumindo um valor fixo igual a $\frac{M}{2}$ amostras.

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para calcular e comparar as curvas de magnitude e atraso de grupo $\tau_g(\omega)$ de um filtro FIR simétrico (Média Móvel de 5 pontos) e de um filtro IIR Butterworth de 2ª ordem.

:::: {include} ./simulacao/simulacao_atraso_grupo.ipynb
::::

No experimento, geraram-se as curvas comparativas de atraso de grupo em função da frequência normalizada (`grafico_atraso_grupo_comparacao.png`).

---

### Discussão dos Resultados

#### 1. Plano de Atraso de Grupo no Filtro FIR
A análise do filtro FIR confirmou que $\tau_g(\omega) = 2,0\text{ amostras}$ mantêm-se absolutamente constante em toda a faixa de frequências observada. Essa propriedade assegura a preservação estrita da envoltória temporal de sinais multiplexados ou transientes.

#### 2. Oscilação de Atraso no Filtro IIR
O filtro IIR Butterworth apresentou um atraso de grupo variável ao longo da faixa passante e de transição, com um pico máximo de $\approx 2,75\text{ amostras}$ na região da frequência de corte ($\omega_c = 0,2\pi$). Essa flutuação comprova numericamente a ocorrência de dispersão temporal em sistemas IIR.