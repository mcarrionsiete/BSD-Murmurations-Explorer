# BSD-Murmurations-Explorer

Experimento **amateur** sobre el fenómeno de las *murmuraciones* en curvas elípticas y
su (posible) relación con el rango — usando datos reales de
[LMFDB](https://www.lmfdb.org/). Es un proyecto de aprendizaje abierto, no una
publicación: el objetivo es entender bien el fenómeno y montar un experimento honesto.

---

## ¿Qué es una murmuración?

Descubiertas por **He, Lee, Oliver y Pozdnyakov (2022)**, las murmuraciones son un
patrón oscilante que aparece **al promediar** los coeficientes de Frobenius de muchas
curvas elípticas a la vez.

Para una curva elíptica `E` y un primo `p` de buena reducción se define la traza de
Frobenius:

```
a_p(E) = p + 1 − #E(F_p)
```

es decir, `p + 1` menos el número de puntos de la curva módulo `p`. Estos `a_p` son
los coeficientes de la función L de la curva.

La murmuración **no es una cantidad por curva**, sino un fenómeno **estadístico sobre
una familia**:

1. Se toman las curvas con conductor en una banda `[N, 2N]`.
2. Se **separan por rango** (rango 0, rango 1, …).
3. Para **cada primo `p`** se promedia `a_p` sobre todas las curvas de ese rango.
4. Se dibuja *(p, media de a_p)*.

El resultado oscila, y las curvas de rango 0 y de rango 1 oscilan **en fases
distintas**. Esa diferencia es la murmuración.

> ⚠️ Importante: las murmuraciones viven en los `a_p` de Frobenius, **no** en los
> coeficientes de Weierstrass `[a1, a2, a3, a4, a6]` de la ecuación de la curva.

## Estado del arte (2024–2026)

- **Zubrilina (2023/24)** demostró la *densidad de murmuración* para formas modulares
  mediante una fórmula de traza explícita. Es el primer resultado teórico del fenómeno.
- Para **curvas elípticas el fenómeno sigue sin explicación teórica completa**.
- **Sawin–Sutherland (2025)** y trabajos relacionados estudian variantes ordenando por
  altura en lugar de por conductor, y familias nuevas.
- Aviso metodológico: **clasificar el rango a partir de los `a_p` ya se hizo con redes
  neuronales** (Kazalicki–Vlah, 2023). Un buen *accuracy* en familias pequeñas no
  significa nada por sí solo. Cualquier aportación nueva tiene que venir de un
  sub-problema estrecho, con `N` grande, *train/test* separados por banda de conductor y
  *baselines* explícitos.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `BSD_Murmurations_Explorer.ipynb` | Notebook inicial del experimento (v1). |
| `requirements.txt` | Dependencias de Python. |
| `De Perelman a las Murmurations — ….md` | Artículo: cómo empezó este proyecto. |
| `LICENSE` | MIT. |

## Datos

Los datos provienen de **LMFDB** (*L-functions and Modular Forms Database*) vía su API
pública. De cada curva interesan, como mínimo, el `conductor`, el `rank` y los
coeficientes `a_p`.

## Cómo ejecutar

```bash
pip install -r requirements.txt
jupyter notebook BSD_Murmurations_Explorer.ipynb
```

O abrirlo directamente en Google Colab.

## Limitaciones y honestidad

Esto es un experimento **amateur, con fines educativos**. No sustituye la revisión de
matemáticos profesionales. La Conjetura de Birch y Swinnerton-Dyer es uno de los
Problemas del Milenio del Clay Mathematics Institute y permanece abierta.

## Licencia

[MIT](LICENSE).
