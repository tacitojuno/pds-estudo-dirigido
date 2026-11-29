# Relatório Técnico Final — Parte 3: Filtros Digitais: Análise, Projeto e Aplicações

---

## 1. Introdução

### 1.1 Contextualização e Percurso Conceitual
No âmbito das disciplinas de Processamento Digital de Sinais dos cursos de Engenharia da Computação e Telemática do Instituto Federal da Paraíba (IFPB — Campus Campina Grande, Período 2026.2), a **Parte 3 do Estudo Dirigido** representa o ápice da formação em análise e modificação de sinais discretos no tempo e na frequência.

Nas etapas anteriores, foram construídos os fundamentos de amostragem, convolução temporal, Transformada de Fourier, Transformada de Laplace e Transformada-Z. Na Parte 3, esses conceitos são integrados para capacitar a equipe a **modelar, simular, projetar e avaliar filtros digitais** aplicados a problemas reais de engenharia.

O percurso conceitual integrado percorre a seguinte cadeia de abstração:
$$\text{Fenômeno Físico} \longrightarrow \text{Sinal Discreto} \longrightarrow \text{Sistema LTI} \longrightarrow \text{Convolução} \longrightarrow \text{Análise de Fourier} \longrightarrow \text{Plano-}z \longrightarrow \text{Projeto de Filtros} \longrightarrow \text{Validação Quantitativa}$$

### 1.2 Objetivos da Parte 3
- Compreender a definição teórica e a interpretação física do processo de filtragem digital.
- Analisar e comparar as duas grandes famílias de arquiteturas: **Filtros FIR (Finite Impulse Response)** e **Filtros IIR (Infinite Impulse Response)**.
- Avaliar a resposta em frequência em termos de magnitude linear, magnitude em decibéis ($G_{\text{dB}}$), resposta de fase desdobrada ($\phi(\omega)$) e atraso de grupo ($\tau_g(\omega)$).
- Relacionar geometricamente a posição de polos ($p_k$) e zeros ($z_m$) no plano complexo $z$ com picos de ressonância, nulos de atenuação e a condição de estabilidade BIBO ($|p_k| < 1$).
- Dominar os métodos clássicos de síntese e projeto de filtros: Método das Janelas para FIR (Retangular, Hann, Hamming, Blackman) e aproximações analógicas para IIR (Butterworth, Chebyshev Tipo I/II, Elíptico).
- Desenvolver e documentar de forma completa um **Mini Projeto Integrador** aplicado ao condicionamento e recuperação de sinais biomédicos de Eletrocardiograma (ECG) corrompidos por ruídos e interferências.

---

## 2. Fundamentação Teórica

### 2.1 Conceito de Filtragem e Sistemas LTI
Um filtro digital é um sistema Linear e Invariante no Tempo (LTI) projetado para modificar seletivamente o conteúdo espectral de uma sequência de entrada $x[n]$, atenuando frequências indesejadas (ruídos, interferências da rede elétrica) e preservando ou amplificando faixas de frequência de interesse clínico ou industrial.

Os quatro tipos fundamentais de resposta seletiva em frequência são:
1. **Passa-Baixas (Low-Pass)**: Permite a passagem de frequências abaixo da frequência de corte ($\omega < \omega_c$) e atenua frequências superiores.
2. **Passa-Altas (High-Pass)**: Permite a passagem de frequências acima da frequência de corte ($\omega > \omega_c$) e atenua componentes contínuas ou de baixa frequência.
3. **Passa-Faixa (Band-Pass)**: Transmite componentes situadas dentro de um intervalo delimitado por duas frequências de corte ($\omega_{c1} < \omega < \omega_{c2}$).
4. **Rejeita-Faixa (Band-Stop / Notch)**: Atenua fortemente uma faixa específica de frequências (como $60\text{ Hz}$ ou $120\text{ Hz}$), transmitindo as demais.

### 2.2 Arquiteturas FIR vs. IIR
- **Filtros FIR (Finite Impulse Response)**: Caracterizados por uma resposta ao impulso $h[n]$ de duração finita ($M+1$ amostras). São estruturas **não recursivas** (sem malha de realimentação), contendo apenas polos concentrados na origem $z = 0$. Apresentam a vantagem crucial de garantirem **estabilidade incondicional** e a possibilidade de **fase estritamente linear**.
- **Filtros IIR (Infinite Impulse Response)**: Caracterizados por uma resposta ao impulso teoricamente infinita devido à presença de **realimentação** (estrutura recursiva). Possuem polos fora da origem ($p_k \neq 0$), atingindo transições espectrais abruptas com ordens reduzidas, porém exigindo rigorosa análise de estabilidade ($|p_k| < 1$) e apresentando resposta de fase não linear.

---

## 3. Formulação Matemática

A tabela a seguir consolida a fundamentação matemática desenvolvida ao longo da Parte 3:

| Domínio / Conceito | Equação Matemática Fundamental | Interpretação das Variáveis e Parâmetros |
| :--- | :--- | :--- |
| **Equação de Diferenças FIR** | $y[n] = \sum_{k=0}^{M} b_k x[n-k]$ | $M$ é a ordem do filtro; $b_k$ são os coeficientes da resposta ao impulso finita $h[k] = b_k$. |
| **Equação de Diferenças IIR** | $y[n] = \sum_{k=0}^{M} b_k x[n-k] - \sum_{k=1}^{N} a_k y[n-k]$ | $N$ é a ordem do denominador; $a_k$ são os coeficientes de realimentação da saída. |
| **Função de Transferência FIR** | $H_{\text{FIR}}(z) = \sum_{k=0}^{M} b_k z^{-k} = \frac{\sum_{k=0}^{M} b_k z^{M-k}}{z^M}$ | Possui $M$ polos fixos na origem ($z = 0$) e $M$ zeros determinados pelas raízes do numerador. |
| **Função de Transferência IIR** | $H_{\text{IIR}}(z) = \frac{\sum_{k=0}^{M} b_k z^{-k}}{1 + \sum_{k=1}^{N} a_k z^{-k}} = K \frac{\prod_{m=1}^{M} (z - z_m)}{\prod_{k=1}^{N} (z - p_k)}$ | $z_m$ são os zeros do sistema; $p_k$ são os polos que determinam a estabilidade e a dinâmica transiente. |
| **Magnitude em Decibéis** | $G_{\text{dB}}(\omega) = 20 \log_{10} |H(e^{j\omega})|$ | Representação logarítmica do ganho; $0\text{ dB} \iff 1,0$; $-3\text{ dB} \iff \frac{1}{\sqrt{2}} \approx 0,7071$; $-20\text{ dB} \iff 0,1$. |
| **Condição de Estabilidade BIBO** | $|p_k| < 1,0, \quad \forall k \in \{1, \dots, N\}$ | Todos os polos devem residir estritamente no interior do círculo unitário no plano complexo $z$. |
| **Fase e Atraso de Grupo** | $\phi(\omega) = \angle H(e^{j\omega}), \quad \tau_g(\omega) = -\frac{d\phi(\omega)}{d\omega}$ | $\phi(\omega)$ é a fase desdobrada; $\tau_g(\omega)$ mede o atraso temporal em amostras sofrido pela envoltória do sinal. |
| **Fase Linear FIR** | $h[n] = h[M-n] \implies \phi(\omega) = -\frac{M}{2} \omega \implies \tau_g = \frac{M}{2}$ | Coeficientes simétricos garantem atraso de grupo plano (constante) e zero distorção de fase. |
| **Método das Janelas (FIR)** | $h[n] = h_d[n] \cdot w[n] \stackrel{\mathcal{F}}{\longleftrightarrow} H(e^{j\omega}) = \frac{1}{2\pi} H_d(e^{j\omega}) * W(e^{j\omega})$ | $h_d[n]$ é a resposta ideal ($\text{sinc}$); $w[n]$ é a janela (Hamming, Blackman) que limita a duração. |
| **Transformada Bilinear (IIR)** | $s = \frac{2}{T_s} \frac{1 - z^{-1}}{1 + z^{-1}}$ | Mapeamento conformal que converte filtros analógicos no semiplano esquerdo ($\text{Re}\{s\} < 0$) para $|z| < 1$. |

---

## 4. Filtros FIR

### 4.1 Conceitos e Estrutura Sem Realimentação
Os filtros FIR são caracterizados por possuírem uma resposta ao impulso de comprimento finito $M+1$. Como a saída $y[n]$ depende unicamente das amostras presentes e passadas da entrada $x[n]$, o filtro não possui realimentação.

O exemplo clássico é o **Filtro de Média Móvel de $M$ pontos**:
$$y[n] = \frac{1}{M} \sum_{k=0}^{M-1} x[n-k] \implies H(z) = \frac{1}{M} \sum_{k=0}^{M-1} z^{-k}$$

### 4.2 Simulação e Investigação do Efeito do Comprimento $M$
Investigou-se o comportamento do filtro de média móvel para $M = 3$, $M = 7$ e $M = 15$:
- Para $M = 3$, $H(z) = \frac{1}{3} (1 + z^{-1} + z^{-2})$ possui zeros em $z = e^{\pm j 2\pi/3}$.
- À medida que $M$ aumenta, a largura da banda passante reduz-se (frequência de corte desloca-se para a esquerda) e a seletividade aumenta.
- O número de nulos espectrais (zeros) é igual a $M-1$. Contudo, a atenuação do primeiro lóbulo lateral permanece limitada em $-13,3\text{ dB}$, evidenciando o fenômeno de truncamento com janela retangular.

---

## 5. Filtros IIR

### 5.1 Conceitos e Estrutura Recursiva
Os filtros IIR utilizam realimentação da saída $y[n-k]$, o que resulta em uma resposta ao impulso $h[n]$ teoricamente infinita.
Considera-se o filtro passa-baixas IIR exponencial de 1ª ordem com coeficiente $\alpha = 0,8$:
$$y[n] = 0,2 x[n] + 0,8 y[n-1] \implies H(z) = \frac{0,2}{1 - 0,8 z^{-1}} = \frac{0,2 z}{z - 0,8}$$

### 5.2 Simulação e Comportamento Temporal/Espectral
- **Resposta ao Impulso**: $h[n] = 0,2 \cdot (0,8)^n u[n]$. A presença do termo $0,8 y[n-1]$ faz com que $h[n]$ decaia suavemente conforme um envelope exponencial infinito.
- **Plano-$z$**: Apresenta um polo real em $z = 0,8$ e um zero na origem $z = 0$.
- **Estabilidade**: Como $|p| = 0,8 < 1,0$, o sistema é BIBO estável.

---

## 6. Polos, Zeros e Estabilidade

### 6.1 Análise Geométrica no Plano-$z$
A resposta em frequência $|H(e^{j\omega})|$ é obtida avaliando a função de transferência sobre o círculo unitário ($z = e^{j\omega}$):
$$|H(e^{j\omega})| = |K| \cdot \frac{\prod_{m=1}^{M} |e^{j\omega} - z_m|}{\prod_{k=1}^{N} |e^{j\omega} - p_k|}$$

- **Zeros ($z_m$)**: A proximidade de um zero ao círculo unitário encurta o vetor do numerador, criando um vale ou nulo de atenuação (*notch*).
- **Polos ($p_k$)**: A proximidade de um polo encurta o vetor do denominador, criando um pico de ressonância/amplificação.
- **Efeito do Raio ($r$)**: A variação do raio de um polo em $r \in \{0,70; 0,85; 0,95\}$ demonstra que à medida que $r \to 1,0$, o pico de ressonância torna-se mais agudo e seletivo.

### 6.2 Critério de Estabilidade BIBO
A simulação da resposta ao impulso $h[n] = p^n u[n]$ sob quatro posições de polos demonstrou:
- $p = 0,5$: Decaimento rápido a zero.
- $p = 0,9$ e $p = 0,99$: Decaimento assintótico válido, porém com constante de tempo longa para $0,99$.
- $p = 1,05$: Como $|p| = 1,05 > 1,0$, $h[n] = (1,05)^n$ diverge exponencialmente, violando a estabilidade BIBO e provocando saturação/estouro de registradores.

---

## 7. Resposta em Frequência

### 7.1 Magnitude e Decibéis
A representação em decibéis $G_{\text{dB}}(\omega) = 20 \log_{10} |H(e^{j\omega})|$ permite visualizar simultaneamente variações de amplitude na banda passante ($0\text{ dB}$) e atenuações severas na banda de rejeição (ex.: $-40\text{ dB}$ ou $-60\text{ dB}$).

### 7.2 Fase Linear vs. Fase Não Linear e Atraso de Grupo
- **Fase Linear**: Apresenta $\phi(\omega) = -\alpha \omega$, resultando em um atraso de grupo constante $\tau_g(\omega) = -\frac{d\phi}{d\omega} = \alpha$. Todas as frequências sofrem exatamente a mesma defasagem temporal, **preservando a forma de onda**.
- **Fase Não Linear (IIR)**: Apresenta inclinação variável na fase, gerando $\tau_g(\omega)$ oscilante. Isso provoca dispersão temporal, onde frequências diferentes chegam ao sinal de saída em tempos distintos, corrompendo a morfologia do sinal.

---

## 8. Projeto de Filtros

### 8.1 Método das Janelas para Filtros FIR
Consiste em truncar a resposta ao impulso ideal $h_d[n] = \frac{\sin(\omega_c n)}{\pi n}$ por uma janela $w[n]$:
- **Retangular**: Menor transição, porém péssima atenuação ($-13\text{ dB}$, fenômeno de Gibbs).
- **Hamming**: Excelente compromisso geral, oferecendo atenuação de $-41\text{ dB}$ na rejeição.
- **Blackman**: Alta atenuação ($-57\text{ dB}$), com transição mais larga.

### 8.2 Famílias de Aproximação IIR
- **Butterworth**: Resposta maximamente plana (*maximally flat*) sem *ripples*.
- **Chebyshev I**: Ondulações na banda passante ($R_p = 1\text{ dB}$), maior seletividade.
- **Chebyshev II**: Banda passante plana e nulos de atenuação na rejeição.
- **Elíptico (Cauer)**: Ondulações na passante e rejeição, atingindo a **máxima seletividade espectral** para a mesma ordem $N$.

---

## 9. Comparação FIR e IIR

A tabela abaixo resume a comparação teórica e experimental consolidada:

| Característica | Filtro FIR (Janela Hamming) | Filtro IIR (Butterworth / Chebyshev) |
| :--- | :---: | :---: |
| **Resposta ao Impulso $h[n]$** | Duração Finita ($M+1$ amostras) | Duração Teoricamente Infinita |
| **Estrutura** | Não Recursiva (Sem realimentação) | Recursiva (Com realimentação) |
| **Fase e Atraso de Grupo** | Fase Linear Estrita ($\tau_g$ constante) | Fase Não Linear ($\tau_g$ variável) |
| **Estabilidade BIBO** | Incondicional (Polos em $z=0$) | Condicional (Exige $|p_k| < 1$) |
| **Ordem para Mesma Seletividade** | Elevada ($N = 50 \dots 80$) | Baixa ($N = 2 \dots 4$) |
| **Custo Computacional** | Alto (Muitas somas e multiplicações) | Baixo (Redução de $\approx 85\%$ nas operações) |

---

## 10. Mini Projeto Integrador

### 10.1 Descrição do Problema Biomédico (ECG)
O Mini Projeto Integrador consistiu no projeto, simulação e avaliação quantitativa de um sistema digital para tratamento de sinal de **Eletrocardiograma (ECG)** contaminado.
- **Sinal Útil**: Traçado de ECG ($f_s = 1000\text{ Hz}$, $N = 2000$ amostras, $75\text{ bpm}$) contendo ondas P, QRS e T na faixa clínica de $0\text{ a } 35\text{ Hz}$.
- **Contaminações**: Ruído de rede elétrica ($60\text{ Hz}$, $0,40\text{ mV}$), ruído muscular ($150\text{ Hz}$, $0,20\text{ mV}$) e ruído branco gaussiano ($\sigma = 0,10\text{ mV}$).

### 10.2 Soluções Projetadas
1. **Filtro FIR**: Passa-baixas com Janela Hamming, $f_c = 35\text{ Hz}$, Ordem $N = 80$ ($81$ coeficientes).
2. **Filtro IIR**: Passa-baixas Butterworth de 4ª Ordem, $f_c = 35\text{ Hz}$ ($10$ coeficientes totais).

---

## 11. Resultados e Discussão

### 11.1 Análise Gráfica no Tempo e na Frequência
- **Sinal de Entrada**: Apresentava $\text{SNR} = -4,83\text{ dB}$, com o traçado do ECG completamente mascarado por oscilações de alta frequência.
- **Saída Filtrada**: Ambos os filtros eliminaram com sucesso os picos espectrais de $60\text{ Hz}$ e $150\text{ Hz}$ na FFT e reconstituíram o traçado temporal do ECG.

### 11.2 Avaliação Quantitativa de Desempenho
A tabela abaixo apresenta os resultados quantitativos obtidos no Mini Projeto Integrador:

| Parâmetro / Métrica | Sinal de Entrada $x[n]$ | Solução FIR (Hamming, $N=80$) | Solução IIR (Butterworth, $N=4$) |
| :--- | :---: | :---: | :---: |
| **Ordem do Filtro ($N$)** | — | $80$ | $4$ |
| **Número de Coeficientes** | — | $81$ | $10$ |
| **Multiplicações por Amostra** | — | $81$ | $9$ |
| **Somas por Amostra** | — | $80$ | $8$ |
| **Fase Linear Causal** | — | Sim ($\tau_g = 40\text{ ms}$) | Não Linear |
| **Erro Médio Quadrático (MSE)** | $0,111200$ | $0,001604$ | $0,001030$ |
| **Relação Sinal-Ruído (SNR)** | $-4,83\text{ dB}$ | $13,54\text{ dB}$ | $15,46\text{ dB}$ |
| **Ganho de SNR ($\Delta\text{SNR}$)** | — | $+18,37\text{ dB}$ | $+20,29\text{ dB}$ |

---

## 12. Conclusões

### 12.1 Síntese dos Conhecimentos Desenvolvidos
- **Compromisso entre Fase e Custo Computacional**: A solução IIR Butterworth de 4ª ordem reduziu o custo computacional em $\approx 89\%$ (9 multiplicações vs 81 no FIR) e entregou maior ganho de SNR ($+20,29\text{ dB}$). No entanto, a solução FIR é a única que garante fase perfeitamente linear em tempo real, evitando distorções morfológicas no complexo QRS.
- **Integração dos Domínios**: A análise unificada confirmou a relação $Y(e^{j\omega}) = X(e^{j\omega}) H(e^{j\omega})$, demonstrando como a teoria matemática sustenta o projeto de sistemas embarcados de filtragem.

---

## 13. Referências

1. OPPENHEIM, Alan V.; SCHAFER, Ronald W. *Discrete-Time Signal Processing*. 3. ed. Upper Saddle River: Pearson, 2010.
2. PROAKIS, John G.; MANOLAKIS, Dimitris G. *Digital Signal Processing: Principles, Algorithms, and Applications*. 4. ed. Upper Saddle River: Pearson, 2007.
3. LYONS, Richard G. *Understanding Digital Signal Processing*. 3. ed. Upper Saddle River: Pearson, 2011.
4. LATHI, Bhagwandas P. *Sinais e Sistemas Lineares*. 2. ed. Porto Alegre: Bookman, 2007.
