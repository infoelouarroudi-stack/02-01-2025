# 📘 Rappels des règles de limites

> **Guide complet de révision** pour maîtriser les calculs de limites : polynômes, fractions rationnelles, racines, trigonométrie, exponentielle et développements limités.

---

## 📚 Table des matières

1. [Polynômes](#-1-polynômes)
2. [Fonctions rationnelles](#-2-fonctions-rationnelles)
3. [Racines carrées](#-3-racines-carrées)
4. [Fonctions trigonométriques](#-4-fonctions-trigonométriques)
5. [Exponentielle](#-5-exponentielle)
6. [Quotients classiques](#-6-quotients-classiques)
7. [Formes indéterminées](#-7-formes-indéterminées-à-traiter)
8. [Exercices d'entraînement](#-exercices-dentraînement)

---

## 🔹 1. Polynômes

Soit $P(x) = a_n x^n + \ldots + a_0$ un polynôme de degré $n$.

### Comportement à l'infini

* **Si $n$ est pair** :
  * $a_n > 0$ ⇒ $\lim\limits_{x\to\pm\infty} P(x) = +\infty$
  * $a_n < 0$ ⇒ $\lim\limits_{x\to\pm\infty} P(x) = -\infty$

* **Si $n$ est impair** :
  * $a_n > 0$ ⇒ $\lim\limits_{x\to+\infty} P(x) = +\infty$ et $\lim\limits_{x\to-\infty} P(x) = -\infty$
  * $a_n < 0$ ⇒ $\lim\limits_{x\to+\infty} P(x) = -\infty$ et $\lim\limits_{x\to-\infty} P(x) = +\infty$

**📌 Exemple** : $\lim\limits_{x\to+\infty}(2x^4 - 5x) = +\infty$

---

## 🔹 2. Fonctions rationnelles

Soit $R(x) = \dfrac{P(x)}{Q(x)}$ avec $P, Q$ polynômes.

### Règle de comparaison des degrés

* **Si $\deg(P) < \deg(Q)$** ⇒ $\lim\limits_{x\to\pm\infty} R(x) = 0$

* **Si $\deg(P) = \deg(Q)$** ⇒ $\lim\limits_{x\to\pm\infty} R(x) = \dfrac{\text{coef. dominant de } P}{\text{coef. dominant de } Q}$

* **Si $\deg(P) > \deg(Q)$** ⇒ limite infinie (signe dépend des coefficients)

**📌 Exemple** : $\lim\limits_{x\to+\infty} \dfrac{3x^2 + 1}{2x^2 + 5} = \dfrac{3}{2}$

---

## 🔹 3. Racines carrées

### Formules essentielles

* $\lim\limits_{x\to+\infty} \dfrac{\sqrt{x^2 + a}}{x} = 1$

* $\lim\limits_{x\to+\infty} \big(\sqrt{x^2 + a} - x\big) = 0$

### 💡 Astuce : multiplication par le conjugué

Pour lever les formes indéterminées $\infty - \infty$, multiplier par le conjugué :

$$\sqrt{A} - \sqrt{B} = \frac{A - B}{\sqrt{A} + \sqrt{B}}$$

**📌 Exemple** : 
$$\lim\limits_{x\to+\infty}(\sqrt{x^2 + 5x} - x) = \lim\limits_{x\to+\infty} \frac{5x}{\sqrt{x^2 + 5x} + x} = \frac{5}{2}$$

---

## 🔹 4. Fonctions trigonométriques

### Propriétés fondamentales

* $\sin x$ et $\cos x$ sont **bornées** : $-1 \leq \sin x, \cos x \leq 1$
* ⇒ Pas de limite en $\pm\infty$

### Limites remarquables (quand $x \to 0$)

$$\boxed{\lim_{x\to 0} \frac{\sin x}{x} = 1} \quad \boxed{\lim_{x\to 0} \frac{\tan x}{x} = 1} \quad \boxed{\lim_{x\to 0} \frac{1 - \cos x}{x^2} = \frac{1}{2}}$$

### Développements limités au voisinage de 0

* $\sin x = x - \dfrac{x^3}{6} + o(x^3)$

* $\cos x = 1 - \dfrac{x^2}{2} + o(x^2)$

* $\tan x = x + \dfrac{x^3}{3} + o(x^3)$

---

## 🔹 5. Exponentielle

### Limites classiques

* $\lim\limits_{x\to+\infty} e^x = +\infty$

* $\lim\limits_{x\to-\infty} e^x = 0$

### Forme remarquable

$$\boxed{\lim_{x\to+\infty} \left(1 + \frac{a}{x}\right)^x = e^a}$$

**Méthode** : Utiliser $\exp\left(x \ln\left(1 + \frac{a}{x}\right)\right)$ avec le DL $\ln(1 + u) \sim u$

---

## 🔹 6. Quotients classiques

### Règles générales

* **Numérateur borné, dénominateur infini** ⇒ limite = $0$

* **Numérateur infini, dénominateur borné** ⇒ limite infinie

### Exemples

* $\lim\limits_{x\to+\infty} \dfrac{\sin x}{x} = 0$ (sinus borné, $x$ infini)

* $\lim\limits_{x\to+\infty} \dfrac{x}{e^x} = 0$ (l'exponentielle l'emporte sur le polynôme)

---

## 🔹 7. Formes indéterminées à traiter

### Les 7 formes indéterminées

$$\frac{\infty}{\infty}, \quad \frac{0}{0}, \quad \infty - \infty, \quad 0 \cdot \infty, \quad 1^\infty, \quad \infty^0, \quad 0^0$$

### Méthodes de résolution

| Forme | Méthode |
|-------|---------|
| $\frac{\infty}{\infty}$ | Diviser par le terme dominant |
| $\frac{0}{0}$ | Simplification, factorisation, développements limités |
| $\infty - \infty$ | Conjugaison (racines) ou mise au même dénominateur |
| $0 \cdot \infty$ | Transformer en quotient |
| $1^\infty$, $\infty^0$, $0^0$ | Forme exponentielle : $\exp(\ln(...))$ |

---

## 🎯 Exercices d'entraînement

### 🔵 Niveau 1 — Techniques directes

1. $\lim\limits_{x\to+\infty}(4x^3 - 2x + 1)$

2. $\lim\limits_{x\to+\infty} \dfrac{6x^2 + 3}{2x^2 - 1}$

3. $\lim\limits_{x\to-\infty}(-x^3 + x)$

4. $\lim\limits_{x\to 0^+} \dfrac{1}{x}$

### 🟡 Niveau 2 — Conjugaison et trigonométrie

5. $\lim\limits_{x\to+\infty} \dfrac{\sqrt{x^2 + 4}}{x}$

6. $\lim\limits_{x\to+\infty} \big(\sqrt{x^2 + 5x} - x\big)$

7. $\lim\limits_{x\to 0} \dfrac{\sin x}{x}$

8. $\lim\limits_{x\to 0} \dfrac{1 - \cos x}{x^2}$

### 🔴 Niveau 3 — Développements limités

9. $\lim\limits_{x\to 0} \dfrac{\sin x - x}{x^3}$

10. $\lim\limits_{x\to 0} \dfrac{\tan x - x}{x^3}$

11. $\lim\limits_{x\to+\infty} x\big(\sqrt{x^2 + 2} - x\big)$

12. $\lim\limits_{x\to+\infty} \left(1 + \dfrac{2}{x}\right)^x$

---

## 📝 Corrections détaillées

<details>
<summary><strong>Niveau 1 — Solutions</strong></summary>

**1)** Polynôme de degré 3, terme dominant $4x^3$ ⇒ **$\boxed{+\infty}$**

**2)** Division par $x^2$ : $\dfrac{6 + 3/x^2}{2 - 1/x^2} \to \dfrac{6}{2}$ ⇒ **$\boxed{3}$**

**3)** Terme dominant $-x^3$, quand $x \to -\infty$ : $x^3 \to -\infty$ donc $-x^3 \to +\infty$ ⇒ **$\boxed{+\infty}$**

**4)** Pour $x > 0$ très petit, $1/x$ très grand ⇒ **$\boxed{+\infty}$**

</details>

<details>
<summary><strong>Niveau 2 — Solutions</strong></summary>

**5)** $\dfrac{\sqrt{x^2 + 4}}{x} = \sqrt{1 + 4/x^2} \to \sqrt{1}$ ⇒ **$\boxed{1}$**

**6)** Conjugaison : $\dfrac{5x}{\sqrt{x^2 + 5x} + x} = \dfrac{5}{\sqrt{1 + 5/x} + 1} \to \dfrac{5}{2}$ ⇒ **$\boxed{5/2}$**

**7)** Limite fondamentale ⇒ **$\boxed{1}$**

**8)** DL : $1 - \cos x \sim x^2/2$ donc $\dfrac{x^2/2}{x^2}$ ⇒ **$\boxed{1/2}$**

</details>

<details>
<summary><strong>Niveau 3 — Solutions</strong></summary>

**9)** DL : $\sin x = x - x^3/6 + o(x^3)$ donc $\dfrac{-x^3/6}{x^3}$ ⇒ **$\boxed{-1/6}$**

**10)** DL : $\tan x = x + x^3/3 + o(x^3)$ donc $\dfrac{x^3/3}{x^3}$ ⇒ **$\boxed{1/3}$**

**11)** $x(\sqrt{x^2 + 2} - x) = \dfrac{2x}{\sqrt{x^2 + 2} + x} = \dfrac{2}{\sqrt{1 + 2/x^2} + 1} \to \dfrac{2}{2}$ ⇒ **$\boxed{1}$**

**12)** Forme $(1 + a/x)^x$ avec $a = 2$ ⇒ **$\boxed{e^2}$**

</details>

---

## 📌 Conseils méthodologiques

1. **Toujours identifier le type de limite** (polynôme, fraction, racine, trigo...)
2. **Repérer la forme indéterminée** le cas échéant
3. **Choisir la bonne technique** (terme dominant, conjugaison, DL...)
4. **Vérifier la cohérence** du résultat (signe, ordre de grandeur)

---

## 🤝 Contribution

Ce document est conçu pour les révisions de mathématiques niveau lycée/début supérieur. N'hésitez pas à l'enrichir ou l'adapter selon vos besoins pédagogiques.

---

**Bonne révision ! 🚀**
