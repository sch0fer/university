## Definicja i postać algebraiczna liczby zespolonej

***Liczba zespolona*** to liczba w postaci:
$$
z = x + iy
$$
gdzie $x, y \in \mathbb{R}$ oraz $i$ to ***jednostka urojona***, czyli element spełniający warunek $i^2 = -1$.

Taki zapis liczby nazywamy ***postacią algebraiczną*** *liczby zespolonej*:
- $\operatorname{Re}(z) = x$ – ***część rzeczywista*** *liczby zespolonej*,
- $\operatorname{Im}(z) = y$ – ***część urojona*** *liczby zespolonej*.

---
#### Przykład
$$
z = 8 - 5i \\
\operatorname{Re}(z) = 8 \\
\operatorname{Im}(z) = -5
$$
---

#### Twierdzenie (Równość liczb zespolonych)
Dla dwóch *liczb zespolonych* $z_1 = x_1 + iy_1$ oraz $z_2 = x_2 + iy_2$:
$$
z_1 = z_2 \iff x_1 = x_2 \land y_1 = y_2
$$
Dwie *liczby zespolone* są równe wtedy i tylko wtedy, gdy ich *części rzeczywiste* oraz *części urojone* są równe.

## Interpretacja geometryczna i płaszczyzna zespolona

Każdej *liczbie zespolonej* $z = x + iy$ przypisujemy wektor (lub punkt) o początku w punkcie $P_0(0, 0)$ i końcu w punkcie $P_z(x, y)$.

- Oś pozioma ($x$) to ***oś rzeczywista*** $\operatorname{Re}(z)$.
- Oś pionowa ($y$) to ***oś urojona*** $\operatorname{Im}(z)$.
- Zbiór wszystkich *liczb zespolonych* przedstawionych na płaszczyźnie jako punkty lub wektory nazywamy ***płaszczyzną zespoloną*** (lub ***płaszczyzną Gaussa***).

Dla $z \neq 0$ kąt pomiędzy dodatnią półosią *osi rzeczywistej* a wektorem nazywamy ***argumentem*** *liczby zespolonej*:
$$
\operatorname{arg}(z) = \varphi + 2k\pi, \quad k \in \mathbb{Z}
$$

***Argument główny*** to taki *argument* *liczby zespolonej*, który spełnia warunek:
$$
\operatorname{Arg}(z) \in [0, 2\pi) \quad \lor \quad \operatorname{Arg}(z) \in (-\pi, \pi]
$$

![[Plaszczyzna_Zespolona.excalidraw]]

## Moduł liczby zespolonej

***Moduł liczby zespolonej*** $z = x + iy$ definiujemy jako długość wektora odpowiadającego tej liczbie na *płaszczyźnie zespolonej*:
$$
|z| = \sqrt{x^2 + y^2}
$$

---
#### Przykład
$$
z = 8 - 5i \\
|z| = \sqrt{8^2 + (-5)^2} = \sqrt{64 + 25} = \sqrt{89}
$$
---

## Działania na liczbach zespolonych

Dla *liczb zespolonych*:
$$
z_1 = x_1 + iy_1 \\
z_2 = x_2 + iy_2
$$
zdefiniowane są następujące operacje:
- ***dodawanie***: $z_1 + z_2 = (x_1 + x_2) + i(y_1 + y_2)$
- ***różnica***: $z_1 - z_2 = (x_1 - x_2) + i(y_1 - y_2)$
- ***mnożenie***: $z_1 \cdot z_2 = (x_1 x_2 - y_1 y_2) + i(x_1 y_2 + x_2 y_1)$
- ***dzielenie***: $\frac{z_1}{z_2} = \frac{z_1 \cdot \overline{z_2}}{z_2 \cdot \overline{z_2}}$, dla $z_2 \neq 0$

---
#### Przykład
$$
z_1 = 2 + 3i, \quad z_2 = 1 - 2i
$$
$$
z_1 + z_2 = (2 + 1) + i(3 - 2) = 3 + i \\
z_1 - z_2 = (2 - 1) + i(3 - (-2)) = 1 + 5i \\
z_1 \cdot z_2 = (2 + 3i)(1 - 2i) = 2 - 4i + 3i + 6 = 8 - i \\
\frac{z_1}{z_2} = \frac{(2 + 3i)(1 + 2i)}{(1 - 2i)(1 + 2i)} = \frac{2 + 4i + 3i - 6}{1 + 4} = \frac{-4 + 7i}{5} = -\frac{4}{5} + \frac{7}{5}i
$$
---

## Sprzężenie zespolone

***Sprzężenie zespolone*** to odbicie *liczby zespolonej* $z$ względem *osi rzeczywistej*. Dla $z = x + iy$ definiujemy liczbę $\overline{z} = x - iy$.

---
#### Przykład
$$
z = 8 - 5i \\
\overline{z} = 8 + 5i
$$
---

![[Sprzezenie_Zespolone.excalidraw]]

#### Własności sprzężenia zespolonego

- $z \cdot \overline{z} = (x + iy)(x - iy) = x^2 + y^2 = |z|^2$
- $z + \overline{z} = (x + iy) + (x - iy) = 2x \implies \operatorname{Re}(z) = \frac{z + \overline{z}}{2}$
- $z - \overline{z} = (x + iy) - (x - iy) = 2iy \implies \operatorname{Im}(z) = \frac{z - \overline{z}}{2i}$
- Dla dowolnych *liczb zespolonych* $z = x + iy$ oraz $w = a + ib$:
    - $\overline{z + w} = \overline{z} + \overline{w}$
    - $\overline{z - w} = \overline{z} - \overline{w}$
    - $\overline{z \cdot w} = \overline{z} \cdot \overline{w}$
    - $\overline{\left(\frac{z}{w}\right)} = \frac{\overline{z}}{\overline{w}}$, dla $w \neq 0$

## Postać trygonometryczna liczby zespolonej

Jeśli oznaczymy $r = |z|$ (*moduł* *liczby zespolonej*), to z trójkąta prostokątnego na *płaszczyźnie zespolonej* otrzymujemy:
- $\frac{x}{r} = \cos\varphi \implies x = r\cos\varphi$
- $\frac{y}{r} = \sin\varphi \implies y = r\sin\varphi$

Podstawiając powyższe zależności do *postaci algebraicznej*, otrzymujemy ***postać trygonometryczną*** *liczby zespolonej*:
$$
z = r(\cos\varphi + i\sin\varphi)
$$

![[Postac_Trygonometryczna.excalidraw]]

---
#### Przykład
$$
z = -\sqrt{3} + i
$$
$$
r = |z| = \sqrt{(-\sqrt{3})^2 + 1^2} = \sqrt{3 + 1} = 2
$$
$$
\begin{cases}
\cos\varphi = -\frac{\sqrt{3}}{2} \\
\sin\varphi = \frac{1}{2}
\end{cases} \implies \varphi = \frac{5}{6}\pi = 150^\circ
$$
$$
z = 2\left(\cos\frac{5}{6}\pi + i\sin\frac{5}{6}\pi\right)
$$
---

## Wzory Eulera i postać wykładnicza

Na mocy ***wzoru Eulera***:
$$
e^{i\varphi} = \cos\varphi + i\sin\varphi
$$
otrzymujemy ***postać wykładniczą*** *liczby zespolonej*:
$$
z = |z| e^{i\varphi}
$$
gdzie $r = |z|$ to *moduł*, a $\varphi = \operatorname{Arg}(z)$ to *argument główny*.

Ze *wzoru Eulera* wynikają również tożsamości na funkcje trygonometryczne:
$$
\cos\varphi = \frac{e^{i\varphi} + e^{-i\varphi}}{2}, \quad \sin\varphi = \frac{e^{i\varphi} - e^{-i\varphi}}{2i}
$$

Jednocześnie dla $\varphi = \pi$:
$$
e^{i \pi} = \cos{\pi} + i \sin{\pi} = -1 \implies e^{i \pi} + 1 = 0
$$

## Wzór de Moivre'a

Dla dowolnej liczby całkowitej $n \in \mathbb{Z}$:
$$
(\cos{\varphi} + i \sin{\varphi})^n = \cos(n\varphi) + i \sin(n\varphi)
$$

Postać wykładnicza wzoru de Moivre'a:
$$
\left(r e^{i\varphi}\right)^n = r^n e^{i n \varphi}
$$

---
#### Przykład
Oblicz wartość wyrażenia $z = (1+i)^8$.

1. Wyznaczenie modułu i argumentu liczby $z_0 = 1 + i$:
   $$
   |z_0| = \sqrt{1^2+1^2} = \sqrt{2}
   $$
   $$
   \begin{cases}
   \sin{\varphi} = \frac{1}{\sqrt{2}} = \frac{\sqrt{2}}{2} \\
   \cos{\varphi} = \frac{1}{\sqrt{2}} = \frac{\sqrt{2}}{2}
   \end{cases} \implies \varphi = \frac{\pi}{4}
   $$

2. Zapis w postaci trygonometrycznej i wykładniczej:
   $$
   z_0 = \sqrt{2}\left(\cos\frac{\pi}{4} + i \sin\frac{\pi}{4}\right) = \sqrt{2} e^{i\frac{\pi}{4}}
   $$

3. Zastosowanie wzoru de Moivre'a dla $n = 8$:
   $$
   z = z_0^8 = (\sqrt{2})^8 \left( \cos\left(8 \cdot \frac{\pi}{4}\right) + i \sin\left(8 \cdot \frac{\pi}{4}\right) \right)
   $$
   $$
   z = 16 \left( \cos(2\pi) + i \sin(2\pi) \right) = 16(1 + 0i) = 16
   $$