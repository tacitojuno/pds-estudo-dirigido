---
title: Tópico 1 - Conceito de Filtragem
---

# Tópico 1 - Conceito de Filtragem

---

## Resumo Conceitual
Um **filtro digital** é um sistema Linear e Invariante no Tempo (LTI) projetado para modificar seletivamente as características espectrais de um sinal discreto $x[n]$. Suas principais aplicações em Engenharia e Processamento Digital de Sinais englobam:
- Remoção e atenuação de ruídos e interferências de alta ou baixa frequência;
- Isolamento e seleção de faixas espectrais de interesse para controle ou análise;
- Eliminação de frequências específicas de interferência (como o ruído de 60 Hz da rede elétrica);
- Suavização e pré-processamento de sinais provenientes de sensores ruidosos.

No domínio da frequência, a ação do filtro é regida pela relação de multiplicação espectral:
$$Y(e^{j\omega}) = X(e^{j\omega}) \cdot H(e^{j\omega})$$

Os quatro tipos fundamentais de filtros seletores de frequência são:
1. **Passa-Baixas (Low-Pass)**: Transmite frequências abaixo da frequência de corte $f_c$ e atenua frequências superiores.
2. **Passa-Altas (High-Pass)**: Transmite frequências acima de $f_c$ e atenua frequências inferiores e componentes DC.
3. **Passa-Faixa (Band-Pass)**: Transmite frequências na faixa $[f_{c1}, f_{c2}]$ e atenua as demais.
4. **Rejeita-Faixa (Band-Stop / Notch)**: Atenua frequências na faixa $[f_{c1}, f_{c2}]$ e transmite as demais.

---

## Formulação Matemática

### Respostas em Magnitude Ideais ($|H(f)|$)
As respostas em magnitude ideais para os quatro tipos de filtros são expressas por:

- **Passa-Baixas Ideal**:
  $$|H_{\text{LP}}(f)| = \begin{cases} 1, & |f| \le f_c \\ 0, & |f| > f_c \end{cases}$$

- **Passa-Altas Ideal**:
  $$|H_{\text{HP}}(f)| = \begin{cases} 0, & |f| < f_c \\ 1, & |f| \ge f_c \end{cases}$$

- **Passa-Faixa Ideal**:
  $$|H_{\text{BP}}(f)| = \begin{cases} 1, & f_{c1} \le |f| \le f_{c2} \\ 0, & \text{caso contrário} \end{cases}$$

- **Rejeita-Faixa Ideal**:
  $$|H_{\text{BS}}(f)| = \begin{cases} 0, & f_{c1} \le |f| \le f_{c2} \\ 1, & \text{caso contrário} \end{cases}$$

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para ilustrar as respostas ideais dos quatro tipos de filtros e demonstrar a ação de um filtro passa-baixas sobre um sinal multicomponente $x(t) = \sin(2\pi \cdot 10 t) + 0.5 \sin(2\pi \cdot 150 t)$ com amostragem $f_s = 1000\text{ Hz}$.

:::: {include} ./simulacao/simulacao_conceito_filtragem.ipynb
::::

No experimento, geraram-se os gráficos das curvas ideais em magnitude (`grafico_conceito_filtragem_ideais.png`) e as respostas temporal e espectral antes e depois da filtragem (`grafico_conceito_filtragem_sinal.png`).

---

### Discussão dos Resultados

#### 1. Ação no Domínio do Tempo
A aplicação do filtro passa-baixas Butterworth de 4ª ordem ($f_c = 50\text{ Hz}$) atenuou completamente as oscilações de alta frequência ($150\text{ Hz}$), resultando em uma curva suave $y[n]$ que acompanha exclusivamente a senoide fundamental de $10\text{ Hz}$.

#### 2. Ação no Domínio da Frequência
A análise por FFT confirmou a manutenção integral da magnitude em $10\text{ Hz}$ ($1.0\text{ V}$) e a eliminação do pico correspondente à frequência de $150\text{ Hz}$, comprovando numericamente a seleção de frequências operada pelo filtro.