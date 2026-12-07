print("""
      
      Sebastian Barrios Gonzales
      Grupo: 213022A_2204
      Fundamentos de la programacion
      Código Fuente: autoría propia
      
      """)

# ==============================================================================
# 1. CONSTANTES DEL SISTEMA (REGLAS DE NEGOCIO POR DEFECTO)
# ==============================================================================
PORCENTAJE_DESCUENTO = 0.15  # 15 % de descuento establecido en el enunciado


# ==============================================================================
# 2. FUNCIONES DE CÁLCULO Y LÓGICA DE NEGOCIO
# ==============================================================================
def calcular_precio_final(
    categoria: str,
    precio_base: float,
    categoria_objetivo: str,
    umbral_precio: float
) -> float:
    """
    Calcula el precio final de un producto aplicando un 15 % de descuento
    únicamente si pertenece a la categoría objetivo y su precio base supera
    el umbral establecido.

    Parámetros:
        categoria (str): Categoría del producto evaluado.
        precio_base (float): Precio original del producto.
        categoria_objetivo (str): Categoría habilitada para la promoción.
        umbral_precio (float): Valor mínimo que debe superar el precio base.

    Retorna:
        float: Precio final con descuento aplicado o el precio base intacto.
    """
    # Normalizamos textos con .strip().lower() para evitar fallos por mayúsculas o espacios
    es_categoria_valida = categoria.strip().lower() == categoria_objetivo.strip().lower()
    supera_umbral = precio_base > umbral_precio

    if es_categoria_valida and supera_umbral:
        descuento = precio_base * PORCENTAJE_DESCUENTO
        return precio_base - descuento
    else:
        return float(precio_base)


def obtener_estadisticas_menu(
    matriz_menu: list,
    categoria_objetivo: str,
    umbral_precio: float
) -> tuple:
    """
    Recorre la matriz para calcular métricas generales sobre las promociones.

    Retorna:
        tuple: (total_productos, productos_con_descuento, ahorro_total)
    """
    total_productos = len(matriz_menu)
    productos_con_descuento = 0
    ahorro_total = 0.0

    for producto in matriz_menu:
        precio_base = producto[2]
        precio_final = calcular_precio_final(
            producto[1], precio_base, categoria_objetivo, umbral_precio
        )
        if precio_final < precio_base:
            productos_con_descuento += 1
            ahorro_total += (precio_base - precio_final)

    return total_productos, productos_con_descuento, ahorro_total


# ==============================================================================
# 3. PROCEDIMIENTOS DE ENTRADA Y VALIDACIÓN DE DATOS
# ==============================================================================
def leer_numero_positivo(mensaje: str) -> float:
    """
    Solicita un valor numérico por consola y valida que sea mayor a cero.
    """
    while True:
        entrada = input(mensaje).strip()
        try:
            valor = float(entrada)
            if valor > 0:
                return valor
            else:
                print("  [!] Error: El valor debe ser mayor a 0. Intente nuevamente.")
        except ValueError:
            print("  [!] Error: Debe ingresar un valor numérico válido.")


def leer_texto_no_vacio(mensaje: str) -> str:
    """
    Solicita una cadena de texto y valida que no esté vacía.
    """
    while True:
        texto = input(mensaje).strip()
        if len(texto) > 0:
            return texto
        print("  [!] Error: Este campo no puede quedar vacío.")


def agregar_producto_a_matriz(matriz_menu: list) -> None:
    """
    Permite registrar un nuevo producto en la matriz del menú siguiendo
    el formato [Nombre del producto, Categoría, Precio base].
    """
    print("\n--- AGREGAR NUEVO PRODUCTO AL MENÚ ---")
    nombre = leer_texto_no_vacio("Ingrese el nombre del producto: ")
    categoria = leer_texto_no_vacio("Ingrese la categoría (Ej. Plato Fuerte, Entrada, Bebida, Postre): ")
    precio_base = leer_numero_positivo("Ingrese el precio base ($): ")

    # Se añade la nueva fila a la matriz
    nuevo_producto = [nombre, categoria, precio_base]
    matriz_menu.append(nuevo_producto)
    print(f"\n  [OK] Producto '{nombre}' agregado correctamente al menú.")


# ==============================================================================
# 4. PROCEDIMIENTOS DE VISUALIZACIÓN (SALIDA)
# ==============================================================================
def mostrar_reporte_promociones(
    matriz_menu: list,
    categoria_objetivo: str,
    umbral_precio: float
) -> None:
    """
    Imprime en pantalla la tabla completa con nombre del producto, categoría,
    precio base, precio final y estado de la promoción.
    """
    print("\n" + "=" * 88)
    print(f"{'REPORTE GENERAL DEL MENÚ Y APLICACIÓN DE PROMOCIONES':^88}")
    print("=" * 88)
    print(
        f"Regla activa -> Descuento: {int(PORCENTAJE_DESCUENTO * 100)}% | "
        f"Categoría objetivo: '{categoria_objetivo}' | "
        f"Precio base > ${umbral_precio:,.0f}"
    )
    print("-" * 88)
    print(
        f"{'PRODUCTO':<28} | {'CATEGORÍA':<14} | {'PRECIO BASE':>13} | "
        f"{'PRECIO FINAL':>13} | {'PROMOCIÓN'}"
    )
    print("-" * 88)

    for fila in matriz_menu:
        nombre = fila[0]
        categoria = fila[1]
        precio_base = fila[2]

        precio_final = calcular_precio_final(
            categoria, precio_base, categoria_objetivo, umbral_precio
        )

        if precio_final < precio_base:
            estado = "Aplica 15% DTO"
        else:
            estado = "Sin descuento"

        print(
            f"{nombre:<28} | {categoria:<14} | ${precio_base:>12,.0f} | "
            f"${precio_final:>12,.0f} | {estado}"
        )

    print("-" * 88)
    total, con_dto, ahorro = obtener_estadisticas_menu(
        matriz_menu, categoria_objetivo, umbral_precio
    )
    print(
        f"Resumen: {total} productos registrados | "
        f"{con_dto} con promoción aplicada | "
        f"Ahorro total ofrecido: ${ahorro:,.0f}"
    )
    print("=" * 88)


def mostrar_menu_opciones() -> None:
    """
    Despliega las opciones disponibles en el menú principal del sistema.
    """
    print("\n--- SISTEMA DE GESTIÓN DE MENÚ - RESTAURANTE ---")
    print("1. Mostrar tabla de productos y precios finales (con promociones)")
    print("2. Agregar un nuevo producto al menú")
    print("3. Modificar criterios de promoción (Categoría objetivo y Umbral)")
    print("4. Salir del programa")


# ==============================================================================
# 5. PROGRAMA PRINCIPAL (CONTROL DE FLUJO)
# ==============================================================================
def main() -> None:
    # Parámetros iniciales de negocio
    categoria_objetivo = "Plato Fuerte"
    umbral_precio = 30000.0

    # Matriz inicial con 8 productos de distintas categorías (cumple >= 6 productos)
    # Formato de cada fila: [Nombre del producto, Categoría, Precio base]
    menu_restaurante = [
        ["Bandeja Paisa Especial", "Plato Fuerte", 38000.0],
        ["Pechuga a la Plancha", "Plato Fuerte", 26000.0],
        ["Churrasco Argentino 300g", "Plato Fuerte", 45000.0],
        ["Salmón en Salsa de Maracuyá", "Plato Fuerte", 30000.0],  # Caso límite exacto (= umbral, no aplica)
        ["Ceviche de Camarón", "Entrada", 32000.0],
        ["Empanadas Vallunas (x4)", "Entrada", 12000.0],
        ["Limonada de Coco", "Bebida", 9500.0],
        ["Cheesecake de Frutos Rojos", "Postre", 14000.0]
    ]

    # Mostramos automáticamente el reporte inicial al arrancar
    mostrar_reporte_promociones(menu_restaurante, categoria_objetivo, umbral_precio)

    # Ciclo principal de interacción con el usuario
    while True:
        mostrar_menu_opciones()
        opcion = input("\nSeleccione una opción (1-4): ").strip()

        if opcion == "1":
            mostrar_reporte_promociones(menu_restaurante, categoria_objetivo, umbral_precio)

        elif opcion == "2":
            agregar_producto_a_matriz(menu_restaurante)
            mostrar_reporte_promociones(menu_restaurante, categoria_objetivo, umbral_precio)

        elif opcion == "3":
            print("\n--- CONFIGURAR NUEVA REGLA DE PROMOCIÓN ---")
            categoria_objetivo = leer_texto_no_vacio("Nueva categoría objetivo: ")
            umbral_precio = leer_numero_positivo("Nuevo umbral de precio base ($): ")
            print("\n  [OK] Reglas de promoción actualizadas correctamente.")
            mostrar_reporte_promociones(menu_restaurante, categoria_objetivo, umbral_precio)

        elif opcion == "4":
            print("\nFinalizando el sistema de gestión del restaurante. ¡Hasta pronto!")
            break

        else:
            print("\n  [!] Opción no válida. Por favor, seleccione un número entre 1 y 4.")


if __name__ == "__main__":
    main()
