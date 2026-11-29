---
title: Tópico 2 - Resposta em Frequência
---

# Tópico 2 - Resposta em Frequência

---

## Resumo Conceitual
A **Resposta em Frequência** $H(e^{j\omega})$ descreve o comportamento em regime permanente de um sistema Linear e Invariante no Tempo (LTI) discreto quando submetido a entradas senoidais. A aplicação da Transformada de Fourier em Tempo Discreto (DTFT) transforma a operação de convolução temporal em uma multiplicação direta no domínio da frequência:
$$y[n] = x[n] * h[n] \stackrel{\mathcal{F}}{\longleftrightarrow} Y(e^{j\omega}) = X(e^{j\omega}) \cdot H(e^{j\omega})$$

Matematicamente, $H(e^{j\omega})$ é obtida avaliando-se a função de transferência $H(z)$ sobre o círculo unitário ($z = e^{j\omega}$), desde que o círculo unitário esteja contido na Região de Convergência (ROC). A resposta em frequência é uma função complexa caracterizada por:
- **Magnitude $|H(e^{j\omega})|$**: O fator de amplificação ou atenuação aplicado à amplitude da entrada em cada frequência $\omega$.
- **Fase $\angle H(e^{j\omega})$**: O deslocamento angular ou atraso de fase introduzido no sinal em cada frequência.

### Parâmetros Característicos da Resposta em Frequência:
- **Banda Passante (Passband)**: Faixa de frequências que atravessam o filtro com pouca ou nenhuma atenuação.
- **Banda de Rejeição (Stopband)**: Faixa de frequências que sofrem forte atenuação.
- **Banda de Transição**: Intervalo de frequências entre a banda passante e a banda de rejeição.
- **Frequência de Corte ($f_c$ ou $\omega_c$)**: Frequência na qual o ganho cai para $-3\text{ dB}$ ($|H(e^{j\omega_c})| = \frac{1}{\sqrt{2}} \approx 0,707$ em relação ao ganho máximo).
- **Ganho e Atenuação**: Razão entre a amplitude de saída e a amplitude de entrada.
- **Seletividade**: Capacidade do filtro de separar frequências contíguas.

---

## Formulação Matemática

Considere o filtro FIR simples de média móvel de 2 pontos:
$$y[n] = \frac{1}{2} x[n] + \frac{1}{2} x[n-1]$$

Aplicando a Transformada-Z:
$$Y(z) = \frac{1}{2} X(z) + \frac{1}{2} z^{-1} X(z) \implies H(z) = \frac{Y(z)}{X(z)} = \frac{1}{2} \left(1 + z^{-1}\right) = \frac{z + 1}{2z}$$

### 1. Resposta ao Impulso $h[n]$
$$h[n] = \mathcal{Z}^{-1}\{H(z)\} = \frac{1}{2}\delta[n] + \frac{1}{2}\delta[n-1] = \begin{cases} 0.5, & n = 0, 1 \\ 0, & \text{caso contrário} \end{cases}$$

### 2. Resposta em Frequência Analítica $H(e^{j\omega})$
Avaliando $H(z)$ para $z = e^{j\omega}$:
$$H(e^{j\omega}) = \frac{1}{2} \left(1 + e^{-j\omega}\right) = \frac{1}{2} e^{-j\omega/2} \left(e^{j\omega/2} + e^{-j\omega/2}\right) = e^{-j\omega/2} \cos\left(\frac{\omega}{2}\right)$$

Dessa expressão analítica, extraem-se a magnitude e a fase:
- **Magnitude**: $|H(e^{j\omega})| = \left| \cos\left(\frac{\omega}{2}\right) \right|, \quad \text{para } \omega \in [0, \pi]$
- **Fase**: $\angle H(e^{j\omega}) = -\frac{\omega}{2} \quad (\text{Fase perfeitamente linear})$

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para analisar a resposta ao impulso $h[n]$ e os diagramas de magnitude e fase do filtro de média móvel de 2 pontos.

:::: {include} ./simulacao/simulacao_resposta_frequencia.ipynb
::::

No experimento, geraram-se o gráfico discreto de hastes para a resposta ao impulso (`grafico_resposta_frequencia_impulso.png`) e as curvas contínuas de magnitude e fase em função da frequência normalizada (`grafico_resposta_frequencia_mag_fase.png`).

---

### Discussão dos Resultados

#### 1. Análise da Magnitude e Seleção de Frequências
- **Frequência Contínua / DC ($\omega = 0$)**: $|H(e^{j 0})| = \cos(0) = 1,0$. O filtro transmite a componente contínua sem atenuação (ganho unitário).
- **Frequência de Corte ($\omega_c = \pi/2 = 0,5\pi\text{ rad/amostra}$)**: $|H(e^{j \pi/2})| = \cos(\pi/4) = \frac{1}{\sqrt{2}} \approx 0,7071$. Define o limite da banda passante em $-3\text{ dB}$.
- **Frequência Máxima / Nyquist ($\omega = \pi$)**: $|H(e^{j \pi})| = \cos(\pi/2) = 0,0$. O zero do sistema localizado em $z = -1$ cancela completamente as frequências na metade da amostragem.

#### 2. Análise da Fase e Preservação de Onda
A resposta de fase $\angle H(e^{j\omega}) = -0,5 \omega$ varia de forma estritamente linear com a frequência. Isso demonstra que o filtro introduz um atraso temporal constante de $0,5$ amostra para todas as componentes de frequência, evitando qualquer distorção de fase (distorção de dispersão) no sinal filtrado.