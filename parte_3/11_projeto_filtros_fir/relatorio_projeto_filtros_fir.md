---
title: Tópico 11 - Projeto de Filtros FIR
---

# Tópico 11 - Projeto de Filtros FIR

---

## Resumo Conceitual
O **Projeto de Filtros FIR (Finite Impulse Response)** consiste em determinar um conjunto finito de coeficientes $b_0, b_1, \dots, b_M$ que aproxima uma resposta em frequência ideal especificada $H_d(e^{j\omega})$.

O **Método das Janelas** é uma das abordagens clássicas mais utilizadas para o projeto de filtros FIR de fase linear. O método fundamenta-se no truncamento da resposta ao impulso ideal $h_d[n]$ (que possui duração infinita, expressa por uma função $\text{sinc}$) mediante a multiplicação por uma função janela de duração finita $w[n]$:
$$h[n] = h_d[n] \cdot w[n]$$

### Compromisso Fundamental das Janelas:
1. **Largura do Lóbulo Principal**: Determina a largura da banda de transição do filtro projetado. Quanto mais estreito o lóbulo principal da janela, mais rápida é a transição entre a banda passante e a banda de rejeição.
2. **Atenuação dos Lóbulos Laterais**: Determina o nível de atenuação das oscilações (*ripples*) na banda de rejeição (fenômeno de Gibbs).
3. **Comparações das Janelas Clássicas**:
   - **Retangular (Boxcar)**: Menor largura de transição, porém péssima atenuação lateral ($-13\text{ dB}$, fenômeno de Gibbs com $9\%$ de oscilação).
   - **Hann**: Atenuação de $-31\text{ dB}$ no primeiro lóbulo lateral.
   - **Hamming**: Atenuação de $-41\text{ dB}$ no primeiro lóbulo lateral (excelente compromisso para aplicações gerais).
   - **Blackman**: Elevada atenuação de $-57\text{ dB}$, à custa de uma banda de transição mais larga.

---

## Formulação Matemática

### 1. Resposta ao Impulso Ideal de um Filtro Passa-Baixas
A resposta ao impulso contínua ideal $h_d[n]$ obtida pela Transformada Inversa de Fourier de uma janela retangular ideal no espectro com frequência de corte $\omega_c$ é dada por:
$$h_d[n] = \frac{\sin(\omega_c (n - M/2))}{\pi (n - M/2)}, \quad \text{para } n \neq M/2$$

Para a amostra central $n = M/2$ (quando $M$ é par, ordem do filtro):
$$h_d[M/2] = \frac{\omega_c}{\pi} = 2 f_c T_s$$

### 2. Multiplicação no Tempo e Convolução na Frequência
A janela $w[n]$ de comprimento $M+1$ trunca $h_d[n]$. Pelo Teorema da Convolução Complexa:
$$h[n] = h_d[n] \cdot w[n] \stackrel{\mathcal{F}}{\longleftrightarrow} H(e^{j\omega}) = \frac{1}{2\pi} H_d(e^{j\omega}) * W(e^{j\omega})$$

O espectro do filtro projetado $H(e^{j\omega})$ corresponde ao espectro ideal $H_d(e^{j\omega})$ suavizado pela resposta em frequência da janela $W(e^{j\omega})$.

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para projetar um filtro passa-baixas FIR de ordem $N = 50$ (51 coeficientes) com frequência de amostragem $f_s = 1000\text{ Hz}$ e frequência de corte $f_c = 150\text{ Hz}$, comparando o desempenho das janelas Retangular, Hamming e Blackman.

:::: {include} ./simulacao/simulacao_projeto_filtros_fir.ipynb
::::

No experimento, geraram-se os coeficientes e o mapa de polos/zeros (`grafico_projeto_fir_impulso_plano_z.png`) e a resposta espectral em dB (`grafico_projeto_fir_comparacao_janelas.png`).

---

### Discussão dos Resultados

#### 1. Verificação de Especificação e Fase Linear
A resposta ao impulso obtida exibe simetria em relação ao ponto central $n = 25$, o que garante resposta de fase perfeitamente linear e atraso de grupo constante em $\tau_g = 25$ amostras. O diagrama de polos e zeros confirma que todos os 50 polos estão concentrados na origem $z = 0$, garantindo estabilidade BIBO incondicional.

#### 2. Comparação de Desempenho entre Janelas
- **Janela Retangular**: Apresenta a transição mais abrupta em torno de $150\text{ Hz}$, porém limita a atenuação na banda de rejeição a apenas $-13\text{ dB}$, mantendo oscilações significativas decorrentes do fenômeno de Gibbs.
- **Janela Hamming**: Proporciona uma atenuação de $-41\text{ dB}$ na banda de rejeição com uma banda de transição bem definida, atendendo com rigor a especificações de engenharia de médio porte.
- **Janela Blackman**: Atinge atenuação superior a $-57\text{ dB}$, suprimindo quase completamente a energia na banda de rejeição, ao custo de um leve alargamento da faixa de transição.