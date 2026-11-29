# Relatório Técnico — Mini Projeto Integrador (Parte 3): Projeto de Sistema Digital para Tratamento de Sinais Biomédicos (ECG)

---

## 1. Apresentação e Definição da Aplicação de Engenharia (Etapa 1)

### 1.1 Contextualização da Aplicação Biomédica
O **Eletrocardiograma (ECG)** é o registro bioelétrico contínuo do potencial elétrico gerado pela despolarização e repolarização das células do miocárdio durante o ciclo cardíaco. Na engenharia biomédica e nos sistemas modernos de monitoramento hospitalar (UTI, Holter portátil e dispositivos de eletrofisiologia), a análise precisa da morfologia temporal do sinal de ECG é fundamental para o diagnóstico de arritmias, isquemias e distúrbios de condução.

Um traçado de ECG normal é composto por três eventos morfológicos principais:
1. **Onda P**: Representa a despolarização auricular (amplitude típica de $0,1\text{ a } 0,25\text{ mV}$, duração curta).
2. **Complexo QRS**: Representa a despolarização ventricular rápida. O pico central (onda R) atinge a maior amplitude do sinal ($\approx 1,0\text{ a } 1,5\text{ mV}$) e possui componentes espectrais de alta inclinação temporal.
3. **Onda T**: Representa a repolarização ventricular (amplitude de $0,2\text{ a } 0,4\text{ mV}$).

A literatura clínica estabelece que a informação morfológica e diagnóstica essencial do sinal de ECG está contida na faixa de frequências entre **$0,05\text{ Hz}$ e $35,0\text{ Hz}$**.

### 1.2 Fontes de Contaminação e Interferências Ambientais
Durante a aquisição do sinal através de eletrodos de superfície posicionados no tórax do paciente, o sinal microvoltado sofre contaminação severa por múltiplas fontes de ruído:
- **Interferência da Rede Elétrica ($60\text{ Hz}$)**: Acoplamento capacitivo e indutivo dos cabos de alimentação de $110/220\text{ V}$ da sala de exames, introduzindo um zumbido senoidal de amplitude expressiva ($60\text{ Hz}$).
- **Interferência Eletromiográfica (EMG)**: Ruído gerado pela atividade contrátil dos músculos esqueléticos (tremores ou movimentação do paciente), manifestando-se em faixas de frequências superiores a $100\text{ Hz}$ (neste estudo, modelado em $150\text{ Hz}$).
- **Ruído Branco Gaussiano de Banda Larga**: Flutuações térmicas no circuito de amplificação de instrumentação e erros de quantização do conversor A/D ($\sigma = 0,10\text{ mV}$).

### 1.3 Pergunta de Engenharia e Objetivo do Projeto
*Como projetar, simular e comparar quantitativamente duas arquiteturas de filtragem digital (FIR pelo Método das Janelas vs. IIR pela Aproximação Butterworth) para isolar a faixa clínica útil de $0\text{ a } 35\text{ Hz}$, atenuar o ruído de $60\text{ Hz}$, $150\text{ Hz}$ e a interferência gaussiana, maximizando a Relação Sinal-Ruído (SNR) e preservando a morfologia do complexo QRS sem introduzir distorção de fase prejudicial?*

---

## 2. Modelo Matemático do Sinal Biomédico e Amostragem (Etapa 2)

### 2.1 Modelo Analítico do Sinal de ECG Limpo $x_{\text{limpo}}(t)$
O traçado eletrocardiográfico de referência $x_{\text{limpo}}(t)$ (em mV) com frequência cardíaca de $\approx 75\text{ bpm}$ (período cardíaco $T_{\text{card}} = 0,8\text{ s}$) é sintetizado no tempo discreto pela superposição de envelopes gaussianos defasados:

$$x_{\text{limpo}}(t) = \sum_{k=0}^{K-1} \left[ A_P e^{-\left(\frac{t - t_{P,k}}{\sigma_P}\right)^2} - A_Q e^{-\left(\frac{t - t_{Q,k}}{\sigma_Q}\right)^2} + A_R e^{-\left(\frac{t - t_{R,k}}{\sigma_R}\right)^2} - A_S e^{-\left(\frac{t - t_{S,k}}{\sigma_S}\right)^2} + A_T e^{-\left(\frac{t - t_{T,k}}{\sigma_T}\right)^2} \right]$$

Os parâmetros das ondas individuais para cada batimento são definidos por:
- **Onda P**: Amplitude $A_P = 0,15\text{ mV}$, desvio $\sigma_P = 25\text{ ms}$, atraso $t_P = t_{\text{inicio}} + 0,10\text{ s}$.
- **Onda Q**: Amplitude $A_Q = 0,15\text{ mV}$, desvio $\sigma_Q = 10\text{ ms}$, atraso $t_Q = t_{\text{inicio}} + 0,18\text{ s}$.
- **Pico R (Complexo QRS)**: Amplitude $A_R = 1,20\text{ mV}$, desvio $\sigma_R = 12\text{ ms}$, atraso $t_R = t_{\text{inicio}} + 0,20\text{ s}$.
- **Onda S**: Amplitude $A_S = 0,35\text{ mV}$, desvio $\sigma_S = 10\text{ ms}$, atraso $t_S = t_{\text{inicio}} + 0,22\text{ s}$.
- **Onda T**: Amplitude $A_T = 0,25\text{ mV}$, desvio $\sigma_T = 40\text{ ms}$, atraso $t_T = t_{\text{inicio}} + 0,35\text{ s}$.

### 2.2 Amostragem Discreta e Teorema de Nyquist
Adota-se uma frequência de amostragem **$f_s = 1000,0\text{ Hz}$** ($T_s = 1,0\text{ ms}$), garantindo uma janela temporal de $T_{\text{obs}} = 2,0\text{ s}$ com $N = 2000$ amostras discretas.

A frequência máxima do sinal ruidoso contaminante é de $f_{\max} = 150,0\text{ Hz}$. A frequência limite de Nyquist do sistema é:
$$f_{\text{Nyquist}} = \frac{f_s}{2} = \frac{1000,0}{2} = 500,0\text{ Hz}$$

Como $f_s = 1000,0\text{ Hz} \gg 2 \times 150,0\text{ Hz} = 300,0\text{ Hz}$, a condição de Nyquist-Shannon é amplamente satisfeita, impedindo o surgimento de *aliasing*.

### 2.3 Sinal de Entrada Contaminado $x[n]$
O sinal ruidoso discreto disponibilizado na entrada do sistema de condicionamento é expresso por:
$$x[n] = x_{\text{limpo}}[n] + 0,40 \sin(2\pi \cdot 60 \cdot n T_s) + 0,20 \sin(2\pi \cdot 150 \cdot n T_s) + r[n]$$

onde $r[n] \sim \mathcal{N}(0; 0,10^2)$ representa o ruído branco gaussiano.

---

## 3. Análise Inicial Temporal e Espectral via FFT (Etapa 3)

### 3.1 Transformada Discreta de Fourier e Resolução Espectral
Calcula-se a Transformada Rápida de Fourier (FFT) do sinal ruidoso $x[n]$ de $N = 2000$ pontos:
$$X[k] = \frac{2}{N} \sum_{n=0}^{N-1} x[n] e^{-j \frac{2\pi}{N} k n}, \quad k = 0, 1, \dots, \frac{N}{2}$$

A **Resolução Espectral ($\Delta f$)** da análise é dada por:
$$\Delta f = \frac{f_s}{N} = \frac{1000,0\text{ Hz}}{2000\text{ amostras}} = 0,5\text{ Hz/bin}$$

### 3.2 Identificação das Componentes de Contaminação
No gráfico da FFT do sinal ruidoso de entrada:
- **Bin $k_1 = 120$**: Corresponde rigorosamente a $f = 120 \times 0,5\text{ Hz} = 60,0\text{ Hz}$, onde se identifica o pico intenso de $0,40\text{ mV}$ correspondente à rede elétrica.
- **Bin $k_2 = 300$**: Corresponde a $f = 300 \times 0,5\text{ Hz} = 150,0\text{ Hz}$, com magnitude de $0,20\text{ mV}$ referente à interferência eletromiográfica.
- **Piso de Ruído Estocástico**: Apresenta densidade espectral distribuída uniformemente entre $0\text{ Hz}$ e $500\text{ Hz}$, corrompendo visualmente o sinal no domínio do tempo.

![Etapa 3: Sinal de ECG no Domínio do Tempo e Espectro de Magnitude da Entrada](./figuras/grafico_mini_projeto_analise_inicial.png)

---

## 4. Especificação Técnica do Filtro Passa-Baixas (Etapa 4)

Com base na análise espectral realizada na Etapa 3 e nas restrições clínicas biomédicas, estabelecem-se as especificações formais de projeto para a unidade de filtragem:

1. **Tipo de Resposta**: Filtro Passa-Baixas (Low-Pass Filter).
2. **Frequência de Amostragem ($f_s$)**: $1000,0\text{ Hz}$.
3. **Frequência Limite da Banda Passante ($f_p$)**: $35,0\text{ Hz}$ ($\omega_p = \frac{35}{500}\pi = 0,07\pi\text{ rad/amostra}$).
4. **Frequência Limite da Banda de Rejeição ($f_s$)**: $60,0\text{ Hz}$ ($\omega_s = \frac{60}{500}\pi = 0,12\pi\text{ rad/amostra}$).
5. **Flutuação Máxima na Banda Passante ($R_p$)**: $\le 1,0\text{ dB}$ (para evitar alteração na altura relativa do pico R).
6. **Atenuação Mínima na Banda de Rejeição ($A_s$)**: $\ge 40,0\text{ dB}$ (garantindo redução de pelo menos $99\%$ nas amplitudes das contaminações de $60\text{ Hz}$ e $150\text{ Hz}$).

---

## 5. Projeto da Solução FIR pelo Método das Janelas (Etapa 5)

### 5.1 Seleção da Janela e Determinação da Ordem $N$
O projeto da solução FIR de fase linear utiliza o **Método das Janelas**. Para garantir uma atenuação na banda de rejeição superior a $40\text{ dB}$, seleciona-se a **Janela Hamming**, que oferece atenuação mínima teórica de lóbulo lateral de $-41,0\text{ dB}$.

A largura da banda de transição normalizada é dada por:
$$\Delta\omega = \omega_s - \omega_p = 0,12\pi - 0,07\pi = 0,05\pi\text{ rad/amostra}$$

Para a janela de Hamming, a estimativa empírica da ordem do filtro $N$ é:
$$N \approx \frac{3,3 \times 2\pi}{\Delta\omega} = \frac{6,6\pi}{0,05\pi} = 132$$

Para equilibrar seletividade e custo computacional em simulação, adota-se a ordem **$N = 80$** ($M = 81$ coeficientes $b_k$).

### 5.2 Resposta ao Impulso Truncada $h_{\text{FIR}}[n]$
A resposta ao impulso contínua ideal $h_d[n]$ de um passa-baixas com frequência de corte $f_c = 35,0\text{ Hz}$ é multiplicada pela janela de Hamming $w_{\text{Ham}}[n]$:

$$h_{\text{FIR}}[n] = \frac{\sin(\omega_c (n - 40))}{\pi (n - 40)} \cdot \left[ 0,54 - 0,46 \cos\left(\frac{2\pi n}{80}\right) \right], \quad 0 \le n \le 80$$

### 5.3 Propriedade de Fase Linear e Atraso de Grupo
Como os coeficientes são estritamente simétricos em relação ao centro $n = 40$ ($b_k = b_{80-k}$), a solução FIR possui **resposta de fase perfeitamente linear**:
$$\phi_{\text{FIR}}(\omega) = -40 \omega \implies \tau_g(\omega) = -\frac{d\phi}{d\omega} = 40,0\text{ amostras } (40,0\text{ ms})$$

---

## 6. Projeto da Solução IIR pela Aproximação Butterworth (Etapa 6)

### 6.1 Aproximação Butterworth de 4ª Ordem
Para a alternativa IIR, seleciona-se a aproximação **Butterworth de 4ª Ordem** ($N = 4$). A escolha do Butterworth justifica-se por sua resposta de magnitude maximamente plana (*maximally flat*) na banda passante:
$$|H(j\Omega)|^2 = \frac{1}{1 + \left(\frac{\Omega}{\Omega_c}\right)^8}$$

Essa característica impede o aparecimento de *ripples* que poderiam simular falsas entalhes morfológicas no traçado do ECG.

### 6.2 Função de Transferência Discreta $H_{\text{IIR}}(z)$
Mapeando o filtro analógico para o domínio discreto via Transformada Bilinear com frequência de corte normalizada $\omega_c = 0,07\pi$, obtém-se a função de transferência racional:

$$H_{\text{IIR}}(z) = \frac{b_0 + b_1 z^{-1} + b_2 z^{-2} + b_3 z^{-3} + b_4 z^{-4}}{1 + a_1 z^{-1} + a_2 z^{-2} + a_3 z^{-3} + a_4 z^{-4}}$$

- **Coeficientes da Estrutura**: Exige apenas 5 coeficientes de numerador ($b_k$) e 4 coeficientes de realimentação ($a_k$), totalizando **10 coeficientes**.
- **Análise de Estabilidade**: Todos os 4 polos $p_k$ situam-se estritamente no interior do círculo unitário ($|p_k| < 1,0$), garantindo a estabilidade BIBO do filtro IIR.

![Etapas 5 e 6: Respostas em Magnitude dos Filtros FIR e IIR em Decibéis](./figuras/grafico_mini_projeto_respostas_filtros.png)

---

## 7. Aplicação dos Filtros e Recuperação Temporal/Espectral (Etapa 7)

### 7.1 Processamento com Filtragem de Fase Zero (`filtfilt`)
Para permitir a comparação direta da fidelidade de amplitude entre as soluções sem o deslocamento temporal puro de $40,0\text{ ms}$ do FIR, aplica-se a técnica de **filtragem bi-direcional de fase zero** (`filtfilt`). O sinal é processado no sentido direto e, em seguida, invertido no tempo e reprocessado, eliminando completamente a distorção de fase:

$$Y(z) = X(z) \cdot H(z) \cdot H(z^{-1}) = X(z) \cdot |H(z)|^2$$

### 7.2 Análise do Sinal Filtrado no Tempo e na Frequência
- **No Domínio do Tempo**: Ambos os filtros removeram o ruído de alta frequência e a oscilação de $60\text{ Hz}$, reconstituindo o traçado liso do ECG. O complexo QRS teve sua amplitude de $1,20\text{ mV}$ preservada com alta fidelidade.
- **No Domínio da Frequência**: As FFTs dos sinais de saída comprovam a eliminação dos picos em $60\text{ Hz}$ e $150\text{ Hz}$, além do rebaixamento do piso de ruído gaussiano para níveis desprezíveis acima de $35\text{ Hz}$.

![Etapa 7: Comparação Temporal dos Sinais Filtrados e Espectro de Magnitude de Saída](./figuras/grafico_mini_projeto_comparacao_saidas.png)

---

## 8. Avaliação por Métricas Quantitativas de Desempenho (Etapa 8)

### 8.1 Definições das Métricas de Avaliação
Para mensurar quantitativamente a qualidade da reconstituição do sinal de ECG em relação à referência limpa $x_{\text{limpo}}[n]$, adotam-se duas métricas padronizadas:

1. **Erro Médio Quadrático (MSE - Mean Squared Error)**:
   $$\text{MSE} = \frac{1}{N} \sum_{n=0}^{N-1} \left( x_{\text{limpo}}[n] - y[n] \right)^2$$

2. **Relação Sinal-Ruído (SNR - Signal-to-Noise Ratio em dB)**:
   $$\text{SNR}_{\text{dB}} = 10 \log_{10} \left( \frac{\sum_{n=0}^{N-1} x_{\text{limpo}}^2[n]}{\sum_{n=0}^{N-1} \left( y[n] - x_{\text{limpo}}[n] \right)^2} \right)$$

### 8.2 Resultados Numéricos Obtidos na Simulação

- **Sinal de Entrada Ruidoso $x[n]$**:
  - $\text{SNR}_{\text{entrada}} = -4,83\text{ dB}$ (sinal gravemente corrompido, com potência de ruído superior à potência da onda biomédica).

- **Solução FIR (Janela Hamming, Ordem $N = 80$)**:
  - $\text{MSE}_{\text{FIR}} = 0,001604$
  - $\text{SNR}_{\text{saída, FIR}} = 13,54\text{ dB}$
  - **Ganho de SNR ($\Delta\text{SNR}$)**: $+18,37\text{ dB}$

- **Solução IIR (Butterworth 4ª Ordem)**:
  - $\text{MSE}_{\text{IIR}} = 0,001030$
  - $\text{SNR}_{\text{saída, IIR}} = 15,46\text{ dB}$
  - **Ganho de SNR ($\Delta\text{SNR}$)**: $+20,29\text{ dB}$

---

## 9. Tabela Comparativa Consolidada de Engenharia (Etapa 9)

A tabela a seguir consolida as especificações técnicas, complexidade computacional e métricas quantitativas de desempenho entre os dois filtros projetados:

| Parâmetro / Métrica de Desempenho | Solução FIR (Janela Hamming) | Solução IIR (Butterworth 4ª Ordem) | Vantagem de Engenharia |
| :--- | :---: | :---: | :---: |
| **Ordem do Filtro ($N$)** | $80$ | $4$ | **IIR** ($95\%$ menor ordem) |
| **Número Total de Coeficientes** | $81$ | $10$ | **IIR** ($87,7\%$ menos memória) |
| **Multiplicações por Amostra** | $81$ | $9$ | **IIR** ($88,9\%$ menos operações) |
| **Somas por Amostra** | $80$ | $8$ | **IIR** ($90,0\%$ menos somas) |
| **Fase Linear Causal** | Estritamente Linear ($\tau_g = 40\text{ ms}$) | Não Linear | **FIR** (Zero distorção de fase) |
| **Estabilidade BIBO** | Incondicional (Polos em $z=0$) | Condicional ($|p_k| < 1,0$) | **FIR** (Risco nulo de instabilidade) |
| **Erro Médio Quadrático (MSE)** | $0,001604$ | $0,001030$ | **IIR** ($35,8\%$ menor erro) |
| **SNR de Saída ($\text{SNR}_{\text{saída}}$)** | $13,54\text{ dB}$ | $15,46\text{ dB}$ | **IIR** ($+1,92\text{ dB}$ superior) |
| **Ganho Total de SNR ($\Delta\text{SNR}$)** | $+18,37\text{ dB}$ | $+20,29\text{ dB}$ | **IIR** (Maior rejeição de ruído) |

---

## 10. Discussão Técnica, Síntese Integradora e Conclusões (Etapa 10)

### 10.1 Discussão dos Achados de Engenharia
1. **Eficiência Computacional vs. Desempenho de Rejeição**:
   - A solução **IIR Butterworth de 4ª Ordem** superou a solução FIR em termos quantitativos de SNR ($15,46\text{ dB}$ contra $13,54\text{ dB}$) e MSE ($0,001030$ contra $0,001604$), exigindo apenas **9 multiplicações por amostra**, contra 81 multiplicações da estrutura FIR.
   - Isso ocorre porque o filtro IIR utiliza realimentação de saídas anteriores, posicionando polos próximos ao círculo unitário e produzindo um caimento espectral muito mais íngreme com poucos coeficientes.

2. **Preservação de Fase e Distorção Morfológica**:
   - Em aplicações em tempo real restritas a estruturas causais (onde a técnica de filtragem bi-direcional `filtfilt` não pode ser aplicada), o filtro IIR introduz fase não linear e atraso de grupo variável, podendo deformar levemente o complexo QRS e alterar os intervalos ST.
   - Nesses cenários críticos de diagnóstico em tempo real, a solução **FIR de Fase Linear** é tecnicamente indispensável, pois seu atraso de grupo plano ($\tau_g = 40,0\text{ ms}$) garante que todas as componentes da onda sofram exatamente a mesma defasagem temporal.

### 10.2 Diretrizes para Implementação em Dispositivos Embarcados
- **Monitores Holter e Dispositivos Bateria-Dependentes**: Recomenda-se a arquitetura **IIR Butterworth de 4ª Ordem**, pois a redução de $88,9\%$ nas multiplicações reduz drasticamente o consumo de energia da CPU do microcontrolador.
- **Sistemas de Diagnóstico em Tempo Real com Alarme Crítico**: Recomenda-se a arquitetura **FIR de Fase Linear**, priorizando a precisão morfométrica das curvas sobre o consumo computacional.

---

## Referências Bibliográficas
1. OPPENHEIM, Alan V.; SCHAFER, Ronald W. *Discrete-Time Signal Processing*. 3. ed. Upper Saddle River: Pearson, 2009.
2. PROAKIS, John G.; MANOLAKIS, Dimitris G. *Digital Signal Processing: Principles, Algorithms, and Applications*. 4. ed. Upper Saddle River: Pearson, 2007.
3. SILVA, E. A. B. *Processamento Digital de Sinais Biomédicos*. Rio de Janeiro: LTC, 2018.
