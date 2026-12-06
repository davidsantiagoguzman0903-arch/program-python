# Fase 5 - Problema 3: Control de inventario

## Descripción
Programa desarrollado en Python que revisa una matriz de inventario y calcula
la cantidad exacta que debe solicitarse para cada artículo cuando el stock
actual es inferior al stock mínimo requerido.

## Requisitos
- Python 3.
- No requiere instalar librerías externas.

## Ejecución
Desde una terminal, en la carpeta del archivo, ejecutar:

```bash
python problema3_inventario.py
```

## Estructura de la matriz
Cada fila contiene:
`[Código del artículo, Nombre del artículo, Stock actual, Stock mínimo requerido]`

## Regla de negocio
- Si el stock actual es menor que el stock mínimo, se solicita la diferencia.
- Si el stock actual es mayor o igual al mínimo, la cantidad a solicitar es cero.

## Funciones
- `calcular_cantidad_a_pedir(stock_actual, stock_minimo)`: calcula la cantidad.
- `generar_informe(matriz_inventario)`: presenta el informe de reabastecimiento.
- `main()`: ejecuta el programa.

## Autor
[Escriba aquí su nombre completo]
