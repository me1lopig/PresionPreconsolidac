# 🧪 PresionPreconsolidac

> Estimación de la presión de preconsolidación a partir de ensayos edométricos con R y la librería `soilphysics`.

## 📌 Descripción

Script en R que calcula la **presión de preconsolidación (σ'p)** de una muestra de suelo a partir de su curva edométrica (índice de poros frente a presión). Aplica y compara varios métodos de forma automática y dibuja el gráfico de cada uno.

## 🧮 Métodos comparados

| Método | Descripción |
|---|---|
| `casagrande` | Construcción gráfica clásica de Casagrande |
| `VCLzero` | Intersección de la línea de compresión virgen con e₀ |
| `reg1` … `reg4` | Métodos de regresión |
| `pacheco` | Método de Pacheco Silva |

## 🗂️ Estructura

```text
PresionPreconsolidac/
├── DaSilva.R                     # Cálculo con todos los métodos
└── PresionPreconsolidacion.Rproj # Proyecto de RStudio
```

## ⚙️ Requisitos

- R 4.x (recomendado RStudio)
- Paquete [`soilphysics`](https://cran.r-project.org/package=soilphysics)

```r
install.packages("soilphysics")
```

## 🚀 Uso

1. Abre `PresionPreconsolidacion.Rproj` en RStudio.
2. Sustituye en `DaSilva.R` los vectores `pres` (presiones, kPa) y `VR` (índice de poros) por los de tu ensayo.
3. Ejecuta el script: se imprime σ'p para cada método y se dibuja su gráfico.

## 🔗 Relacionados

- [PySigmaP](https://github.com/me1lopig/PySigmaP): el mismo problema en Python.

---

## 👤 Autor

**Germán López Pineda** · [GitHub @me1lopig](https://github.com/me1lopig) · [Directorio de repositorios](https://me1lopig.github.io)
