# Checkout Fidelización (Puntos + Tarjeta)

Interfaz de checkout moderna y responsive para una aplicación de fidelización. Permite combinar puntos con pago en tarjeta respetando reglas por producto.

## Reglas implementadas
- Auriculares Sony: mínimo 50% en puntos (10,000 pts). Resto en tarjeta.
- Bono Amazon $50: 100% en puntos (5,000 pts) bloqueado, sin tarjeta.
- Puntos disponibles del usuario: 15,000 pts (se valida que la combinación no exceda el saldo).

## Estructura
- `index.html`: UI con Tailwind (CDN), sliders, totales en tiempo real.

## Ejecutar
Abra el archivo `index.html` directamente en su navegador (doble clic) o sirva la carpeta con un servidor simple:

```zsh
python3 -m http.server 5500 --directory /Users/juanfelipebuiles/projects/check_out_juju
# Luego visite: http://localhost:5500/index.html
```

## Notas de diseño
- Paleta: teal corporativo, blanco y grises neutros.
- Íconos para puntos y tarjeta integrados como SVG.
- Totales finales visibles: "Total a pagar en Puntos" y "Total a pagar en Tarjeta".

