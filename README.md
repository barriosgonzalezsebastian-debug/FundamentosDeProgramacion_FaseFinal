print("""
      
      Sebastian Barrios Gonzales
      Grupo: 213022A_2204
      Fundamentos de la programacion
      Código Fuente: autoría propia
      
      """)


# 1. DEFINICIÓN DE CONSTANTES (REGLAS DE NEGOCIO)

CATEGORIA_OBJETIVO = "Plato Fuerte"
UMBRAL_PRECIO = 30000
PORCENTAJE_DESCUENTO = 0.15  # Equivalente al 15 %



# 2. MÓDULOS / FUNCIONES
 
def calcular_precio_final(categoria: str, precio_base: float) -> float:
    """
    Calcula el precio final de un producto aplicando un 15 % de descuento
    únicamente si pertenece a la categoría objetivo y su precio base supera
    el umbral establecido.

    Parámetros:
        categoria (str): Categoría a la que pertenece el producto.
        precio_base (float): Valor original del producto.

    Retorna:
        float: Precio final con el descuento aplicado (si cumple condiciones)
               o el precio base sin modificaciones.
    """
    # Evaluación de ambas condiciones simultáneamente con el operador lógico 'and'
    if categoria.lower() == CATEGORIA_OBJETIVO.lower() and precio_base > UMBRAL_PRECIO:
        monto_descuento = precio_base * PORCENTAJE_DESCUENTO
        precio_final = precio_base - monto_descuento
        return precio_final
    else:
        return float(precio_base)


def mostrar_menu_con_promociones(matriz_menu: list) -> None:
    """
    Recorre la matriz de productos, invoca el cálculo de precio final
    e imprime en consola el reporte formateado.

    Parámetros:
        matriz_menu (list): Matriz con formato [Nombre, Categoría, Precio base].
    """
    print("=" * 72)
    print(f"{'REPORTE DE PRECIOS Y PROMOCIONES DEL RESTAURANTE':^72}")
    print("=" * 72)
    print(f"Condición de promoción: 15% DTO en '{CATEGORIA_OBJETIVO}' > ${UMBRAL_PRECIO:,.0f}")
    print("-" * 72)
    print(f"{'PRODUCTO':<28} | {'PRECIO BASE':>15} | {'PRECIO FINAL':>15} | {'ESTADO'}")
    print("-" * 72)

    # Estructura repetitiva para recorrer cada fila de la matriz
    for fila in matriz_menu:
        nombre_producto = fila[0]
        categoria_producto = fila[1]
        precio_base = fila[2]

        # Llamada a la función modular para obtener el precio final
        precio_final = calcular_precio_final(categoria_producto, precio_base)

        # Indicador visual para verificar fácilmente si aplicó descuento
        estado = "Con 15% DTO" if precio_final < precio_base else "Precio normal"

        print(
            f"{nombre_producto:<28} | "
            f"${precio_base:>14,.0f} | "
            f"${precio_final:>14,.0f} | "
            f"{estado}"
        )

    print("=" * 72)



# 3. PROGRAMA PRINCIPAL (BLOQUE DE EJECUCIÓN)

def main():
    # Matriz con 7 productos (supera el requisito mínimo de 6)
    # Estructura de cada fila: [Nombre del producto, Categoría, Precio base]
    menu_restaurante = [
        ["Bandeja Paisa Especial", "Plato Fuerte", 38000],   # Cumple categoría y precio > 30000 -> Aplica 15%
        ["Pechuga a la Plancha", "Plato Fuerte", 26000],     # Cumple categoría, pero precio <= 30000 -> No aplica
        ["Churrasco Argentino 300g", "Plato Fuerte", 45000], # Cumple categoría y precio > 30000 -> Aplica 15%
        ["Ceviche de Camarón", "Entrada", 32000],            # Precio > 30000, pero otra categoría -> No aplica
        ["Empanadas Vallunas (x4)", "Entrada", 12000],       # No cumple ninguna condición -> No aplica
        ["Limonada de Coco", "Bebida", 9500],                # No cumple ninguna condición -> No aplica
        ["Cheesecake de Frutos Rojos", "Postre", 14000]      # No cumple ninguna condición -> No aplica
    ]

    # Ejecución del procedimiento principal de visualización
    mostrar_menu_con_promociones(menu_restaurante)


if __name__ == "__main__":
    main()
