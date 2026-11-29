---
title: Tópico 3 - Magnitude em Decibéis
---

# Tópico 3 - Magnitude em Decibéis

---

## Resumo Conceitual
A **Magnitude em Decibéis (dB)** representa a resposta de ganho de um sistema Linear e Invariante no Tempo (LTI) em uma escala logarítmica proporcional à amplitude ou à potência do sinal. No processamento de sinais, a conversão da magnitude linear $|H(e^{j\omega})|$ para a escala logarítmica em decibéis é dada por:
$$G_{\text{dB}}(\omega) = 20 \log_{10} |H(e^{j\omega})|$$

### Vantagens da Representação em Decibéis:
1. **Visualização Ampla de Dinâmica Espectral**: Permite examinar simultaneamente ganhos unitários próximos de $1,0$ (na banda passante) e atenuações severas na banda de rejeição (ex.: $-40\text{ dB}$, $-60\text{ dB}$ ou $-80\text{ dB}$), que ficariam imperceptíveis e comprimidas no eixo linear próximo de zero.
2. **Propriedade Aditiva de Sistemas em Cascata**: A resposta total em decibéis de sistemas conectados em série corresponde à soma algébrica das respostas individuais em decibéis:
   $$H_{\text{total}}(z) = H_1(z) \cdot H_2(z) \implies G_{\text{total, dB}}(\omega) = G_{1, \text{dB}}(\omega) + G_{2, \text{dB}}(\omega)$$
3. **Caracterização Padronizada de Limites**: Facilita a definição de parâmetros como o ponto de meia-potência ($-3\text{ dB}$), atenuação mínima na banda de rejeição e flutuações (*ripple*).

---

## Formulação Matemática

### 1. Conversão entre Amplitude, Potência e Decibéis
- **Escala baseada em Razão de Amplitude**:
  $$G_{\text{dB}} = 20 \log_{10}\left(\frac{A_{\text{saída}}}{A_{\text{entrada}}}\right) \iff \frac{A_{\text{saída}}}{A_{\text{entrada}}} = 10^{\frac{G_{\text{dB}}}{20}}$$
- **Escala baseada em Razão de Potência**:
  $$\text{Como } P \propto A^2 \implies P_{\text{dB}} = 10 \log_{10}\left(\frac{P_{\text{saída}}}{P_{\text{entrada}}}\right) = 10 \log_{10}\left(\frac{A_{\text{saída}}}{A_{\text{entrada}}}\right)^2 = 20 \log_{10}\left(\frac{A_{\text{saída}}}{A_{\text{entrada}}}\right)$$

### 2. Interpretação de Valores Notáveis em Decibéis
- **$0\text{ dB}$ (Ganho Unitário)**: $20 \log_{10}(1.0) = 0\text{ dB}$. A amplitude de saída é idêntica à de entrada ($A_{\text{saída}} = A_{\text{entrada}}$).
- **$-3\text{ dB}$ (Frequência de Corte / Meia-Potência)**: $20 \log_{10}\left(\frac{1}{\sqrt{2}}\right) \approx -3.01\text{ dB}$. A amplitude atinge $\approx 70.71\%$ da entrada e a potência cai para a metade ($P_{\text{saída}} = 0.5 P_{\text{entrada}}$).
- **$-20\text{ dB}$ (Atenuação de $10\times$)**: $20 \log_{10}(0.1) = -20\text{ dB}$. A amplitude de saída é reduzida a $10\%$ da entrada.
- **$-40\text{ dB}$ (Atenuação de $100\times$)**: $20 \log_{10}(0.01) = -40\text{ dB}$. A amplitude de saída é reduzida a $1\%$ da entrada.

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para comparar diretamente as curvas de resposta de magnitude de um filtro de média móvel de 4 pontos em escala linear e em escala logarítmica em decibéis.

:::: {include} ./simulacao/simulacao_magnitude_decibeis.ipynb
::::

No experimento, geraram-se os gráficos comparativos entre a magnitude linear e a magnitude em dB (`grafico_magnitude_decibeis_comparacao.png`).

---

### Discussão dos Resultados

#### 1. Resolução e Inspecção de Atenuação Profunda
Na curva de magnitude linear, a resposta aproxima-se assintoticamente do zero nas frequências superiores, impossibilitando a diferenciação entre vales secundários. Na curva expressa em decibéis, observa-se claramente a atenuação de $-13\text{ dB}$ no primeiro lóbulo secundário e os nulos (*zeros*) que atingem atenuações inferiores a $-60\text{ dB}$.

#### 2. Localização das Linhas de Referência
A sobreposição das linhas de referência confirma a equivalência física entre as representações: o ponto de corte $-3\text{ dB}$ alinha-se com a razão $0.7071$, enquanto o nível de $-20\text{ dB}$ marca rigorosamente a atenuação por um fator de $10$, comprovando a eficácia da escala em dB para especificações de filtros.