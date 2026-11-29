---
title: Tópico 6 - Comparação FIR e IIR
---

# Tópico 6 - Comparação entre Filtros FIR e IIR

---

## Resumo Conceitual
A seleção entre arquiteturas de **Filtros FIR (Finite Impulse Response)** e **Filtros IIR (Infinite Impulse Response)** é uma das decisões mais críticas no projeto de sistemas de Processamento Digital de Sinais. Ambas as famílias apresentam compromissos (*trade-offs*) bem definidos entre seletividade espectral, resposta de fase, custo computacional e estabilidade.

### Síntese das Principais Diferenças:
1. **Resposta de Fase e Atraso de Grupo**:
   - **Filtro FIR**: Pode ser projetado com fase estritamente linear ($\angle H(e^{j\omega}) = -\alpha \omega$), garantindo um atraso de grupo constante $\tau_g(\omega) = \alpha$. Isso preserva a forma temporal de sinais complexos (como áudio, imagens e sinais biomédicos).
   - **Filtro IIR**: Apresenta resposta de fase não linear inerente. O atraso de grupo varia com a frequência, podendo introduzir dispersão e distorção de fase na saída.
2. **Eficiência Computacional e Ordem do Filtro**:
   - **Filtro FIR**: Requer ordens $M$ elevadas (de dezenas a centenas de coeficientes) para atingir bandas de transição estreitas e atenuações profundas na banda de rejeição.
   - **Filtro IIR**: Atinge alta seletividade e transições abruptas com ordens $N$ significativamente menores (poucos coeficientes), reduzindo drasticamente o número de multiplicações e somas por amostra.
3. **Estabilidade e Efeitos de Quantização**:
   - **Filtro FIR**: Estrutura não recursiva com polos confinados à origem ($z = 0$), sendo **incondicionalmente estável**.
   - **Filtro IIR**: Estrutura recursiva com polos no plano complexo ($p_k \neq 0$). Exige validação rigorosa ($|p_k| < 1$) e apresenta maior vulnerabilidade a erros de quantização de coeficientes em hardware de ponto fixo.

---

## Formulação Matemática

### 1. Comparação entre Funções de Transferência
- **Filtro FIR (Ordem $M$)**:
  $$H_{\text{FIR}}(z) = \sum_{k=0}^{M} b_k z^{-k} = \frac{\sum_{k=0}^{M} b_k z^{M-k}}{z^M}$$
- **Filtro IIR (Ordem $N$)**:
  $$H_{\text{IIR}}(z) = \frac{\sum_{k=0}^{M} b_k z^{-k}}{1 + \sum_{k=1}^{N} a_k z^{-k}} = \frac{B(z)}{A(z)}$$

### 2. Avaliação de Custo Computacional por Amostra
- **FIR**: Exige $M + 1$ multiplicações e $M$ somas por amostra calculada.
- **IIR**: Exige $(M + 1) + N$ multiplicações e $M + N$ somas por amostra calculada. Para uma mesma especificação de corte e transição, como $N_{\text{IIR}} \ll M_{\text{FIR}}$, o custo do IIR é substancialmente menor.

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para comparar o desempenho de um filtro FIR (Média Móvel de 7 pontos, ordem 6) e um filtro IIR (Butterworth passa-baixas de 2ª ordem) com frequências de corte similares.

:::: {include} ./simulacao/simulacao_comparacao_fir_iir.ipynb
::::

No experimento, geraram-se as curvas sobrepostas de magnitude em decibéis e fase contínua em função da frequência normalizada (`grafico_comparacao_fir_iir.png`).

---

### Discussão dos Resultados

#### 1. Resposta em Magnitude e Seletividade
O filtro IIR Butterworth de 2ª ordem (apenas 6 coeficientes) apresentou uma atenuação na banda de rejeição significativamente superior à do filtro FIR de Média Móvel de ordem 6 (7 coeficientes), que sofre com o alto nível dos lóbulos secundários (limitados a $-13,3\text{ dB}$). O filtro IIR é mais eficiente para rejeitar frequências indesejadas com menor ordem.

#### 2. Resposta de Fase
A curva de fase do filtro FIR exibe uma reta perfeitamente linear em toda a banda passante, enquanto o filtro IIR exibe uma curvatura acentuada na banda de transição. Essa não-linearidade do IIR altera os tempos relativos de chegada de diferentes componentes espectrais, sendo desaconselhada para aplicações onde a preservação temporal da forma de onda é crítica.