---
title: Tópico 14 - Aplicação de Filtros a Sinais
---

# Tópico 14 - Aplicação de Filtros a Sinais

---

## Resumo Conceitual
A **aplicação prática de filtros digitais** a sinais reais ou simulados representa a etapa final de síntese, onde os conceitos de resposta em frequência, transformada de Fourier e convolução são mobilizados para resolver problemas práticos de atenuação de ruído e separação espectral [1, 2].

Sinais físicos reais frequentemente contêm a sobreposição de:
- **Componentes de Sinal Útil**: Faixas de frequência que carregam a informação física ou de engenharia de interesse.
- **Interferências Tonais**: Componentes senoidais de frequências discretas indesejadas (como a interferência de 60 Hz ou 120 Hz da rede elétrica) [1, 2].
- **Ruído Aleatório de Banda Larga**: Flutuações estocásticas induzidas por sensores, conversores A/D ou canais de transmissão.

O objetivo da filtragem digital é modificar seletivamente o espectro do sinal de entrada $X(e^{j\omega})$, multiplicando-o pela resposta em frequência do filtro $H(e^{j\omega})$, de modo que a saída $Y(e^{j\omega}) = X(e^{j\omega}) \cdot H(e^{j\omega})$ preserve as componentes de interesse e elimine as indesejadas [1, 2].

---

## Formulação Matemática

### 1. Modelo do Sinal de Entrada Composto
Considera-se o sinal discreto de entrada formado pela soma de componentes determinísticas e estocásticas [2]:
$$x[n] = A_1 \cos\left(2\pi \frac{f_1}{f_s} n + \phi_1\right) + A_2 \cos\left(2\pi \frac{f_2}{f_s} n + \phi_2\right) + r[n]$$

em que $f_s$ é a frequência de amostragem, $f_1$ é a frequência da informação útil, $f_2$ é a frequência de interferência e $r[n]$ é o ruído gaussiano de média nula [2].

### 2. Filtragem no Domínio do Tempo e da Frequência
- **No Domínio do Tempo (Convolução)**:
  $$y[n] = x[n] * h[n] = \sum_{k=0}^{M} b_k x[n-k] - \sum_{k=1}^{N} a_k y[n-k]$$

- **No Domínio da Frequência (Multiplicação)**:
  $$Y(e^{j\omega}) = X(e^{j\omega}) \cdot H(e^{j\omega})$$

### 3. Espectro de Magnitude da Saída
$$|Y(e^{j\omega})| = |X(e^{j\omega})| \cdot |H(e^{j\omega})|$$

Se $|H(e^{j\omega_1})| = 1,0$ (banda passante) e $|H(e^{j\omega_2})| \approx 0,0$ (banda de rejeição), a saída conterá apenas a informação na frequência $\omega_1$, eliminando a componente em $\omega_2$ [1, 2].

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para processar um sinal composto por uma senoide útil de $10\text{ Hz}$, uma interferência de $120\text{ Hz}$ e ruído branco gaussiano, utilizando um filtro passa-baixas FIR projetado com janela Hamming ($f_c = 40\text{ Hz}$, ordem $N = 50$) [1, 2].

:::: {include} ./simulacao/simulacao_aplicacao_filtros_sinais.ipynb
::::

No experimento, geraram-se os gráficos no tempo e espectro da entrada (`grafico_aplicacao_sinais_tempo_espectro.png`) e as respostas temporais e espectrais do sinal filtrado (`grafico_aplicacao_sinais_filtrado.png`).

---

### Discussão dos Resultados

#### 1. Recuperação Temporal do Sinal Útil
A observação do gráfico no domínio do tempo confirma que o sinal de entrada $x[n]$ apresentava forte corrupção visual devida às oscilações rápidas do ruído e da interferência de $120\text{ Hz}$. Após a filtragem, o sinal $y[n]$ recuperou perfeitamente a senoide limpa de $10\text{ Hz}$, sem distorção na amplitude peak-to-peak.

#### 2. Validação Espectral por FFT
A análise das Transformadas Rápidas de Fourier (FFT) confirma numericamente a relação $Y(e^{j\omega}) = X(e^{j\omega}) H(e^{j\omega})$:
- O pico espectral em $10\text{ Hz}$ manteve magnitude de $1,0\text{ V}$.
- O pico de interferência em $120\text{ Hz}$ sofreu atenuação completa (redução a $0,0\text{ V}$).
- O piso de ruído acima da frequência de corte de $40\text{ Hz}$ foi plenamente suprimido, comprovando o atendimento ao objetivo de filtragem [1, 2].