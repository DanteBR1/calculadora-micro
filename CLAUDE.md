# Calculadora de Demandas Marshallianas — Cobb-Douglas

## Stack técnico (NO instalar nada más)
- HTML5 + CSS3 + JavaScript vanilla — un solo archivo: index.html
- KaTeX via CDN → render de fórmulas LaTeX
- Plotly.js via CDN → gráfico interactivo (curvas + punto óptimo)
- Sin frameworks, sin build tools, sin npm

## CDNs exactas (copiar tal cual en el <head>)
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.css">
<script src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/contrib/auto-render.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/plotly.js-basic-dist-min@2.35.2/plotly-basic.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

## Modelo económico

### Función de utilidad Cobb-Douglas:
U(x, y) = x^α · y^β

### Parámetros (inputs del usuario):
| Parámetro | Descripción       | Rango        | Default |
|-----------|-------------------|--------------|---------|
| α (alpha) | Exponente de x    | 0.01 – 5.0  | 0.5     |
| β (beta)  | Exponente de y    | 0.01 – 5.0  | 0.5     |
| Pₓ        | Precio del bien x | 0.01 – 9999 | 2       |
| Pᵧ        | Precio del bien y | 0.01 – 9999 | 3       |
| m         | Ingreso           | 0.01 – 9999 | 120     |

### Fórmulas de las demandas marshallianas:
x* = (α / (α + β)) · (m / Pₓ)
y* = (β / (α + β)) · (m / Pᵧ)
U* = (x*)^α · (y*)^β

### TMS en el óptimo:
TMS = (α·y*) / (β·x*)    — debe ser igual a Pₓ/Pᵧ

### Multiplicador de Lagrange:
λ* = (α · (x*)^(α-1) · (y*)^β) / Pₓ
Interpretación: utilidad marginal del ingreso

### Proporciones de gasto:
Gasto en x: Pₓ·x* = (α/(α+β))·m    → proporción: α/(α+β)
Gasto en y: Pᵧ·y* = (β/(α+β))·m    → proporción: β/(α+β)

## Secciones de la página (en este orden)

### 1. Header
Título: "Calculadora de Demandas Marshallianas"
Subtítulo: "Cobb-Douglas · U(x,y) = x^α · y^β"

### 2. Panel de Inputs
- 5 inputs numéricos con labels claros: α, β, Pₓ, Pᵧ, m
- Cada input con su rango de validación
- Botón "Calcular" prominente (full-width o centrado, con color de acento)
- Botón secundario "Restaurar defaults"
- Si algún input es inválido (≤ 0 o vacío): borde rojo + tooltip con el error
- Al cargar la página, calcular automáticamente con los valores default

### 3. Cards de Resultados
Mostrar en cards/grid:
- x* (demanda óptima de x) con su fórmula
- y* (demanda óptima de y) con su fórmula
- U* (utilidad máxima)
- Gasto en x: Pₓ·x* y porcentaje del ingreso
- Gasto en y: Pᵧ·y* y porcentaje del ingreso
- Verificación: suma de gastos = m ✓

### 4. Gráfico con Plotly.js (OBLIGATORIO)
Mostrar en un mismo gráfico interactivo:

a) Recta presupuestaria (línea azul sólida):
   y = (m - Pₓ·x) / Pᵧ, desde x=0 hasta x=m/Pₓ

b) Curva de indiferencia que pasa por (x*, y*) (línea naranja):
   y = (U* / x^α)^(1/β)
   → Generar 200 puntos en x ∈ [0.01, x_max]
   → x_max = min(m/Pₓ × 2, valor donde y < 0.01)
   → Filtrar puntos donde y > m/Pᵧ × 1.8

c) Punto óptimo (x*, y*): marcador rojo grande con label "Óptimo (x*, y*)"

Configuración de Plotly:
- layout.xaxis.title = "Cantidad de X"
- layout.yaxis.title = "Cantidad de Y"
- layout.xaxis.rangemode = "tozero"
- layout.yaxis.rangemode = "tozero"
- layout.xaxis.range = [0, m/Pₓ × 1.4]
- layout.yaxis.range = [0, m/Pᵧ × 1.4]
- layout.paper_bgcolor y plot_bgcolor = color del fondo del tema
- layout.font.color = color del texto del tema
- Mostrar leyenda con los 3 elementos
- Habilitar hover con coordenadas
- config: {responsive: true, displayModeBar: false}

### 5. Procedimiento paso a paso (con KaTeX)
Cada paso en un div colapsable/acordeón. Renderizar fórmulas con KaTeX.
Todos los pasos se expanden al hacer clic en "Calcular".
IMPORTANTE: Mostrar TANTO la fórmula general COMO la sustitución numérica.

PASO 1 — Planteamiento del problema
Mostrar: "Maximizar U(x,y) = x^{α}·y^{β} sujeto a Pₓ·x + Pᵧ·y = m"
Luego con números: "Maximizar U(x,y) = x^{0.5}·y^{0.5} sujeto a 2x + 3y = 120"

PASO 2 — Lagrangiano
General: L = x^α·y^β + λ(m − Pₓ·x − Pᵧ·y)
Numérico: L = x^{0.5}·y^{0.5} + λ(120 − 2x − 3y)

PASO 3 — Condiciones de Primer Orden (CPO)
∂L/∂x = α·x^{α-1}·y^β − λ·Pₓ = 0
∂L/∂y = β·x^α·y^{β-1} − λ·Pᵧ = 0
∂L/∂λ = m − Pₓ·x − Pᵧ·y = 0
Luego con números sustituidos.

PASO 4 — Condición de optimalidad (TMS = Pₓ/Pᵧ)
Dividir CPO1/CPO2: (α·y)/(β·x) = Pₓ/Pᵧ
Numérico: (0.5·y)/(0.5·x) = 2/3 → y = (2/3)x

PASO 5 — Resolver el sistema
Despejar y de condición de optimalidad: y = (β·Pₓ)/(α·Pᵧ) · x
Sustituir en restricción: Pₓ·x + Pᵧ·[(β·Pₓ)/(α·Pᵧ)·x] = m
Simplificar y obtener x*
Numérico: 2x + 3·(2/3)x = 120 → 2x + 2x = 120 → x* = 30

PASO 6 — Obtener y*
Sustituir x* en la expresión de y
Numérico: y* = (2/3)·30 = 20

PASO 7 — Resultado final
Mostrar: x* = [fórmula] = [valor], y* = [fórmula] = [valor]
Utilidad: U* = (x*)^α · (y*)^β = [valor]
Multiplicador: λ* = [valor] → "un peso adicional de ingreso aumenta la utilidad en λ*"

PASO 8 — Verificación
✓ Restricción: Pₓ·x* + Pᵧ·y* = [cálculo] = m
✓ TMS = Pₓ/Pᵧ: (α·y*)/(β·x*) = [cálculo] = Pₓ/Pᵧ
✓ Proporción de gasto: α/(α+β) = [valor] → coincide con Pₓ·x*/m

## Diseño visual
- Tema oscuro: fondo #0f1117, cards #1a1d2e, bordes #2a2d3e
- Acento primario: #4f8ef7 (azul), secundario: #f7934f (naranja)
- Tipografía: "Inter" para texto, "JetBrains Mono" para fórmulas y código
- Cards con border-radius: 12px, sombra sutil
- Responsive: flex/grid que funcione en desktop y tablet
- Procedimiento en acordeón colapsable (todos abiertos por default tras calcular)
- Transiciones suaves al expandir/colapsar pasos
- Inputs con estados: normal, focus (borde azul), error (borde rojo)

## Manejo de errores
- Si α ≤ 0 o β ≤ 0: mostrar "Los exponentes deben ser positivos"
- Si Pₓ ≤ 0 o Pᵧ ≤ 0: mostrar "Los precios deben ser positivos"
- Si m ≤ 0: mostrar "El ingreso debe ser positivo"
- Si algún campo vacío: borde rojo + "Campo requerido"
- No calcular hasta que todos los inputs sean válidos

## GitHub Pages
El archivo final debe funcionar abriendo index.html directamente.
No usar rutas absolutas — todo via CDN o inline.
Sin dependencias locales.