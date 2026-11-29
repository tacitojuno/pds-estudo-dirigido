---
title: Tópico 12 - Projeto de Filtros IIR
---

# Tópico 12 - Projeto de Filtros IIR

---

## Resumo Conceitual
O **Projeto de Filtros IIR (Infinite Impulse Response)** fundamenta-se no aproveitamento das aproximações analógicas clássicas (como Butterworth, Chebyshev e Elíptico) convertidas para o domínio discreto através da Transformada Bilinear ou Invariância ao Impulso.

As famílias de aproximação IIR diferenciam-se fundamentalmente pelo compromisso assumido entre a suavidade da curva espectral e a inclinação da banda de transição:

1. **Butterworth (Maximamente Plano)**: Apresenta resposta estritamente monotônica e maximamente plana (*maximally flat*) tanto na banda passante quanto na banda de rejeição, sem ondulações (*ripples*). Apresenta a transição mais suave para uma dada ordem $N$.
2. **Chebyshev Tipo I**: Incorpora oscilações equiripple na banda passante em troca de uma taxa de atenuação mais íngreme na transição do que o Butterworth.
3. **Chebyshev Tipo II (Inverso)**: Mantém a banda passante maximamente plana e aloca os zeros para formar oscilações equiripple na banda de rejeição, criando nulos de atenuação profundos.
4. **Elíptico (Cauer)**: Incorpora oscilações equiripple tanto na banda passante quanto na banda de rejeição. É a aproximação que atinge a **máxima seletividade espectral** (transição mais abrupta) para uma dada ordem $N$.

---

## Formulação Matemática

### 1. Polinômios de Aproximação Analógica
A resposta de magnitude ao quadrado das famílias clássicas é expressa por:
- **Butterworth**: $|H(j\Omega)|^2 = \frac{1}{1 + \left(\frac{\Omega}{\Omega_c}\right)^{2N}}$
- **Chebyshev I**: $|H(j\Omega)|^2 = \frac{1}{1 + \epsilon^2 T_N^2\left(\frac{\Omega}{\Omega_c}\right)}$, onde $T_N(x)$ representa os Polinômios de Chebyshev de 1ª espécie.
- **Elíptico**: $|H(j\Omega)|^2 = \frac{1}{1 + \epsilon^2 U_N^2\left(\frac{\Omega}{\Omega_c}\right)}$, onde $U_N(x)$ representa as Funções Racionais Elípticas de Jacobian.

### 2. Mapeamento para o Tempo Discreto via Transformada Bilinear
O plano contínuo $s$ é mapeado no plano discreto $z$ por meio da relação conformal:
$$s = \frac{2}{T_s} \frac{1 - z^{-1}}{1 + z^{-1}}$$

Esse mapeamento transforma o eixo imaginário $j\Omega$ sobre o círculo unitário $z = e^{j\omega}$, preservando a estabilidade BIBO ao converter polos no semiplano esquerdo ($\text{Re}\{s\} < 0$) para o interior do círculo unitário ($|p_k| < 1$).

---

## Investigação e Simulação Computacional

A simulação computacional foi desenvolvida em Python no ambiente Jupyter Notebook para projetar e comparar filtros passa-baixas de 4ª ordem ($N = 4$) com $f_s = 1000\text{ Hz}$ e $f_c = 150\text{ Hz}$ entre as quatro famílias clássicas IIR.

:::: {include} ./simulacao/simulacao_projeto_filtros_iir.ipynb
::::

No experimento, geraram-se o mapa de polos e zeros do filtro Elíptico (`grafico_projeto_iir_plano_z.png`) e as curvas comparativas de magnitude em decibéis (`grafico_projeto_iir_comparacao_familias.png`).

---

### Discussão dos Resultados

#### 1. Análise de Seletividade e Oscilações (*Ripples*)
- **Butterworth**: A curva confirma ausência total de *ripples*, porém com a maior largura da banda de transição entre as quatro aproximações.
- **Chebyshev Tipo I**: A introdução do *ripple* de $1\text{ dB}$ na banda passante reduziu sensivelmente a largura de transição em relação ao Butterworth.
- **Elíptico**: Apresentou o caimento mais abrupto, atingindo a atenuação de $-40\text{ dB}$ imediatamente após a frequência de corte de $150\text{ Hz}$, comprovando a máxima eficiência espectral por polo ativo.

#### 2. Análise de Estabilidade e Polos
O mapeamento do plano complexo $z$ para o filtro Elíptico de 4ª ordem confirmou que os 4 polos residem no interior do círculo unitário ($|p_k| < 1.0$), garantindo estabilidade BIBO, enquanto os zeros situam-se exatamente sobre a borda $|z| = 1.0$, originando os nulos de atenuação na banda de rejeição.