

1.  **Cales son as bandas de frecuencia e os límites de emisión conducida que establece**
**a norma para os dispositivos de clase 2 medida polo método de tensión?**

Obtenemos los límites de **pico** de los dispositivos de clase 2 de la norma UNE-EN 55025 (Tabla 5).
 
| Banda | Intervalo (MHz) | Pico (dBµV) | Cuasipico (dBµV) | Media (dBµV) |
|-------|-----------------|-------------|------------------|--------------|
| LW | 0,15 – 0,30 | 100 | 87 | 80 |
| MW | 0,53 – 1,8 | 78 | 65 | 58 |
| SW | 5,9 – 6,2 | 71 | 58 | 51 |
| FM | 76 – 108 | 56 | 43 | 36 |
| TV Band I | 41 – 88 | 52 | – | 42 |
| CB | 26 – 28 | 62 | 49 | 42 |
| VHF | 30 – 54 | 62 | 49 | 42 |
| VHF | 68 – 87 | 56 | 43 | 36 |


![Límites de clase 2](./imgs/TablaLimites.png)


![Frecuencia emisiones](./imgs/TablaNormativa.png)




![Frecuencia emisiones](./imgs/FreqEmis.png)

---

2. **Cal é a tensión media na carga? Cal é a potencia media entregada á carga? Cal é a frecuencia de conmutación do convertedor?**

	- Realizar unha transformada rápida de Fourier (FFT) da corrente sobre un intervalo de
	500 μs considerando un número de mostras igual a 131 072, co obxectivo de conseguir un
	rango aproximado de frecuencias na FFT de 108 MHz. Para obter unha estimación das emisións
	conducidas multiplicar o valor da corrente polos seguintes factores de escala:
	- √2 para obter valores de amplitude.
	- 50 Ω para obter os valores de emisión de tensión correspondentes.
	- 106 μV/V para obter o resultado final en dB(μV)

Poner la siguiente línea en la expresión de la FFT de salida del circuito simulado:

$$I(V1)\cdot 50\cdot 1e6 \cdot sqrt(2)$$

![Frecuencia emisiones](./imgs/expression_editor.png)


![Frecuencia emisiones](./imgs/FFT_emis.png)


- La frecuencia del primer pico es de 600kHz

- Aquí podemos ver si se cumple la norma (viendo los picos y si son mayores del límite), para ello hay que corregir, porque la simulación da valores en eficaz (multiplica por raíz de 2 para compensar), y pasar de microvoltias

- El valor medio medido del voltaje: 3.2651V, el de la corriente: -787.83 mA.

- Frecuencia de conmutador: 600kHz

![Frecuencia emisiones](./imgs/noFilter_mag.png)

---

3. **Que frecuencias son as que superan os límites de pico establecidos pola norma? En que frecuencia de cada unha das bandas se dá o pico máximo de emisión? Que atenuación mínima A (expresada en dB) debería introducir o filtro de entrada en cada unha destas frecuencias para cumprir a norma? O ficheiro de configuración LT3975_no_filter.plt pode empregarse para cargar automaticamente os límites para a clase 2 establecidos pola norma UNE-EN 55025.**

Se cargaron en la FFT de `I(V1)` sin filtro los límites de pico de clase 2 (`LT3975_no_filter.plt`). En cada banda se tomó el armónico de mayor nivel dentro de su intervalo, leído con los cursores de LTspice. La atenuación mínima se obtiene como

$$A\,[\text{dB}] = \text{nivel del pico}\,[\text{dB}\mu\text{V}] - \text{límite de pico}\,[\text{dB}\mu\text{V}]$$

| Banda | Intervalo (MHz) | f del pico máximo | Nivel (dBµV) | Límite de pico (dBµV) | A (dB) |
|-------|-----------------|-------------------|--------------|-----------------------|--------|
| LW | 0,15 – 0,30 | 300 kHz | 105,13 | 100 | 5,1 |
| MW | 0,53 – 1,8 | 600 kHz | 154,59 | 78 | 76,6 |
| SW | 5,9 – 6,2 | 5,992 MHz | 130,50 | 71 | 59,5 |
| FM | 76 – 108 | 85,698 MHz | 112,36 | 56 | 56,4 |
| TV Band I | 41 – 88 | 41,95 MHz | 118,62 | 52 | 66,6 |
| CB | 26 – 28 | 26,968 MHz | 122,38 | 62 | 60,4 |
| VHF | 30 – 54 | 36,556 MHz | 120,35 | 62 | 58,4 |
| VHF | 68 – 87 | 70,716 MHz | 113,57 | 56 | 57,6 |

![Frecuencia emisiones](./imgs/FFT_emis.png)

---

4. **Calcular a máxima impedancia admisible no filtro de entrada para cada unha das frecuencias anteriores. Para valores de A superiores a 20 dB, esta impedancia pode calcularse aproximadamente por medio da ecuación Z = 50 Ω/10(A/20) .**

Para $A > 20$ dB se usa la aproximación del guion:
 
$$Z_{max} \approx \frac{50\ \Omega}{10^{A/20}}$$
 
En LW, donde $A = 5{,}1$ dB, esa aproximación no vale y se usa la expresión exacta del divisor:
 
$$Z_{max} = \frac{50\ \Omega}{10^{A/20} - 1}$$
  
| Banda | fpico | A (dB) | Zmax |
|-------|-------|--------|------|
| LW | 300 kHz | 5,1 | 62,2 Ω |
| MW | 600 kHz | 76,6 | 7,40 mΩ |
| SW | 5,992 MHz | 59,5 | 53,0 mΩ |
| FM | 85,698 MHz | 56,4 | 76,0 mΩ |
| TV Band I | 41,95 MHz | 66,6 | 23,3 mΩ |
| CB | 26,968 MHz | 60,4 | 47,9 mΩ |
| VHF | 36,556 MHz | 58,4 | 60,5 mΩ |
| VHF | 70,716 MHz | 57,6 | 66,1 mΩ |
 
La elección del condensador se hace en la pregunta siguiente, porque la impedancia de un condensador cambia con la frecuencia.

---

5. **Calcular a capacidade mínima do condensador de entrada (ZC = 1/(2πf C)) que asegura os requisitos de impedancia máxima do filtro de entrada en tódalas frecuencias. Escoller un valor de capacidade entre os seguintes valores comerciais: 10 µF, 22 µF, 68 µF e 100 µF.**

Despejando de $Z_C = 1/(2\pi f C)$ y exigiendo $Z_C \le Z_{max}$:
 
$$C_{min} = \frac{1}{2\pi f\, Z_{max}}$$
 
| Banda | fpico | Zmax | Cmin |
|-------|-------|------|------|
| LW | 300 kHz | 62,2 Ω | 8,5 nF |
| MW | 600 kHz | 7,40 mΩ | **35,8 µF** |
| SW | 5,992 MHz | 53,0 mΩ | 502 nF |
| FM | 85,698 MHz | 76,0 mΩ | 24,4 nF |
| TV Band I | 41,95 MHz | 23,3 mΩ | 163 nF |
| CB | 26,968 MHz | 47,9 mΩ | 123 nF |
| VHF | 36,556 MHz | 60,5 mΩ | 72,0 nF |
| VHF | 70,716 MHz | 66,1 mΩ | 34,0 nF |

- El condensador tiene que cumplir en **todas** las frecuencias, así que se toma la **mayor** de las capacidades mínimas: 35,8 µF (banda MW). De los valores comerciales, el menor que la supera es **68 µF**, y es el que se usa en adelante.

![Circuito Electrónico con filtro](./imgs/LISN_filtro.png)

---

6. **Con este condensador, cúmprese coa normas de emisións conducidas? A que frecuencia se obtén o pico máximo de emisión e que marxe existe respecto ao límite imposto pola norma a esa frecuencia?**

Se simuló `LT3975_lisn.asc` con la LISN de la norma (apartado E.2.1: L = 5 µH, C = 1 µF y 0,1 µF, R = 1 kΩ y 50 Ω) y un condensador de entrada ideal de 68 µF. Se hizo la FFT de `V(lisn)` con la expresión `V(lisn)*1e6*sqrt(2)`, y en cada banda se anotó el armónico de mayor nivel. El margen se calcula como

$$\text{margen}\,[\text{dB}] = \text{límite de pico} - \text{nivel del pico}$$

| Banda | Intervalo (MHz) | f del pico máximo | Nivel (dBµV) | Límite de pico (dBµV) | Margen (dB) |
|-------|-----------------|-------------------|--------------|-----------------------|-------------|
| LW | 0,15 – 0,30 | 288 kHz | 25,57 | 100 | 74,4 |
| MW | 0,53 – 1,8 | 600 kHz | 72,51 | 78 | **5,5** |
| SW | 5,9 – 6,2 | 5,992 MHz | 29,56 | 71 | 41,4 |
| FM | 76 – 108 | 79,106 MHz | −12,42 | 56 | 68,4 |
| TV Band I | 41 – 88 | 41,95 MHz | 0,80 | 52 | 51,2 |
| CB | 26 – 28 | 26,968 MHz | 8,61 | 62 | 53,4 |
| VHF | 30 – 54 | 30,564 MHz | 5,64 | 62 | 56,4 |
| VHF | 68 – 87 | 69,518 MHz | −11,94 | 56 | 67,9 |

**Se cumple la norma** en todas las bandas, porque todos los márgenes son positivos. El pico máximo de emisión está en **600 kHz** (la frecuencia de conmutación), con **72,51 dBµV**. Es también la banda más crítica: su límite de pico es 78 dBµV y el margen es de solo **5,5 dB**.

Como comprobación, la atenuación del filtro a 600 kHz es 154,59 − 72,51 = 82,1 dB, mayor que los 76,6 dB exigidos en la pregunta 3 (82,1 − 76,6 = 5,5 dB de margen).

![FFT con Cmin (comercial): 68uF](./imgs/ConCIdeal-68uF.png)

---

7. **Calcular a indutancia serie equivalente (ESL) máxima admisible no condensador de entrada que garanta que a impedancia do filtro non supera os máximos calculados anteriormente. Esta ESL pode calcularse aproximadamente, desprezando a impedancia do condensador de entrada, como ESL = Z/(2πf ).**

$$\text{ESL}_{max} = \frac{Z_{max}}{2\pi f}$$

| Banda | fpico | Zmax | ESLmax |
|-------|-------|------|--------|
| LW | 300 kHz | 62,2 Ω | 33,0 µH |
| MW | 600 kHz | 7,40 mΩ | 1,96 nH |
| SW | 5,992 MHz | 53,0 mΩ | 1,41 nH |
| FM | 85,698 MHz | 76,0 mΩ | 0,141 nH |
| TV Band I | 41,95 MHz | 23,3 mΩ | **0,0885 nH** |
| CB | 26,968 MHz | 47,9 mΩ | 0,282 nH |
| VHF | 36,556 MHz | 60,5 mΩ | 0,263 nH |
| VHF | 70,716 MHz | 66,1 mΩ | 0,149 nH |

Como el condensador real tiene una única ESL, hay que cumplir la **más restrictiva**: **ESL ≈ 0,088 nH** (redondeando hacia abajo desde 0,0885 nH), impuesta por TV Band I a 41,95 MHz.

![Modificación del parámetro](./imgs/InductanciaEnSerie.png)

---

8. **Cúmprese coa norma? Que efecto ten a ESL nas emisións conducidas?**

Se repitió la simulación de `LT3975_lisn.asc` con el condensador de 68 µF y una ESL de 0,088 nH (88 pH), el máximo admisible calculado en la pregunta 7. **Se sigue cumpliendo la norma**: ningún armónico supera el límite de pico de clase 2.

El pico máximo continúa en **600 kHz**, con **70,83 dBµV** y un margen de **7,2 dB** respecto al límite de MW (78 dBµV). Es 1,7 dB menor que con el condensador ideal (72,51 dBµV).

Efecto de la ESL: por debajo de la frecuencia de autorresonancia (≈ 2 MHz) la reactancia inductiva de la ESL se resta a la capacitiva del condensador, y por eso en 600 kHz la impedancia baja un poco y el pico también. Por encima de la autorresonancia el condensador se comporta como una inductancia, con $|Z_C| \approx 2\pi f\,\text{ESL}$. Su impedancia crece con la frecuencia y el filtro atenúa menos las emisiones de alta frecuencia. Con 0,088 nH, a 41,95 MHz la reactancia es de unos 23 mΩ, igual a la impedancia máxima admisible de esa banda, así que la ESL está justo en el límite de lo que el diseño tolera.

![FFT de V(lisn) con C = 68 µF y ESL = 0,088 nH](./imgs/ConLparasitaEnC-88pH.png)

---

9. **Calcular a resistencia serie equivalente (ESR) máxima admisible no condensador que garanta que non se supera a impedancia máxima no filtro de entrada en tódalas frecuencias. A impedancia do condensador de filtro considerando a ESR e a ESL pode calcularse como Z_C = √(R² + (2πfL − 1/(2πfC))²).**

Con C = 68 µF y ESL = 0,088 nH, e igualando $Z_C = Z_{max}$ en cada frecuencia, se despeja la ESR:

$$\text{ESR}_{max}(f) = \sqrt{Z_{max}^2 - \left(2\pi f L - \frac{1}{2\pi f C}\right)^2}$$

| Banda | fpico | Zmax | ESRmax |
|-------|-------|------|--------|
| LW | 300 kHz | 62,2 Ω | 62,2 Ω |
| MW | 600 kHz | 7,40 mΩ | 6,49 mΩ |
| SW | 5,992 MHz | 53,0 mΩ | 52,9 mΩ |
| FM | 85,698 MHz | 76,0 mΩ | 59,4 mΩ |
| TV Band I | 41,95 MHz | 23,3 mΩ | **2,96 mΩ** |
| CB | 26,968 MHz | 47,9 mΩ | 45,5 mΩ |
| VHF | 36,556 MHz | 60,5 mΩ | 57,0 mΩ |
| VHF | 70,716 MHz | 66,1 mΩ | 53,4 mΩ |

La ESR tiene que cumplir en todas las bandas, así que se toma la menor: **ESR ≈ 3 mΩ**, la de TV Band I. Se simuló con C = 68 µF, ESL = 0,088 nH y ESR = 3 mΩ.

![Modificación del parámetro](./imgs/ResistenciaEnSerie.png)

---

10. **Cúmprese coa norma? Calcular a frecuencia de autorresonancia do condensador fres = 1/(2π√LC). En que intervalo de frecuencias ten efecto a ESR do condensador nas emisións conducidas?**

**Sí se cumple la norma.** Con C = 68 µF, ESL = 0,088 nH y ESR = 3 mΩ, el pico máximo sigue en **600 kHz**, con **73,25 dBµV**. El límite de MW es 78 dBµV, así que el margen es de **4,7 dB**. Ningún otro pico supera su límite.

La frecuencia de autorresonancia es

$$f_{res} = \frac{1}{2\pi\sqrt{LC}} = \frac{1}{2\pi\sqrt{0{,}088\ \text{nH}\cdot 68\ \mu\text{F}}} \approx 2{,}06\ \text{MHz}$$

La ESR solo se nota **cerca de la autorresonancia**, porque ahí la parte capacitiva y la inductiva se cancelan y lo que queda de impedancia es la ESR. Con estos valores, ocurre entre unos **0,7 y 6 MHz**. En la simulación se aprecia en el pico de 600 kHz, que sube de 70,83 a 73,25 dBµV (unos 2,4 dB) al añadir la ESR. Por debajo de ese intervalo domina el condensador, y por encima, la ESL.

![FFT de V(lisn) con C = 68 µF, ESL = 0,088 nH y ESR = 3mΩ](./imgs/pregunta10_R3m_L88pH.png)

---

11. **No caso de teres utilizado intelixencia artificial para a realización da práctica, indica que ferramentas concretas empregaches, para que tarefas e como as aplicaches.**

