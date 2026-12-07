print("""
      
      Sebastian Barrios Gonzales
      Grupo: 213022A_2204
      Fundamentos de la programacion
      Código Fuente: autoría propia
      
      """)

# Constantes de negocio
PORCENTAJE_DESCUENTO = 0.15


def calcular_precio_final(
    categoria: str,
    precio_base: float,
    categoria_objetivo: str,
    umbral_precio: float
) -> float:
    es_valida = categoria.strip().lower() == categoria_objetivo.strip().lower()
    if es_valida and precio_base > umbral_precio:
        return precio_base - (precio_base * PORCENTAJE_DESCUENTO)
    return float(precio_base)


def obtener_estadisticas(matriz_menu: list, categoria_objetivo: str, umbral_precio: float) -> tuple:
    total = len(matriz_menu)
    con_dto = 0
    ahorro = 0.0
    for prod in matriz_menu:
        base = prod[2]
        final = calcular_precio_final(prod[1], base, categoria_objetivo, umbral_precio)
        if final < base:
            con_dto += 1
            ahorro += (base - final)
    return total, con_dto, ahorro


def leer_numero_positivo(mensaje: str) -> float:
    while True:
        try:
            val = float(input(mensaje).strip())
            if val > 0:
                return val
            print("  [!] Error: Debe ser mayor a 0.")
        except ValueError:
            print("  [!] Error: Ingrese un valor numérico válido.")


def leer_texto_no_vacio(mensaje: str) -> str:
    while True:
        texto = input(mensaje).strip()
        if texto:
            return texto
        print("  [!] Error: Este campo no puede estar vacío.")


def agregar_producto(matriz_menu: list) -> None:
    print("\n--- AGREGAR PRODUCTO ---")
    nombre = leer_texto_no_vacio("Nombre del producto: ")
    categoria = leer_texto_no_vacio("Categoría: ")
    precio = leer_numero_positivo("Precio base ($): ")
    matriz_menu.append([nombre, categoria, precio])
    print(f"  [OK] Producto '{nombre}' agregado exitosamente.")


def mostrar_reporte(matriz_menu: list, categoria_objetivo: str, umbral_precio: float) -> None:
    print("\n" + "=" * 80)
    print(f"{'REPORTE DE MENÚ Y PROMOCIONES':^80}")
    print("=" * 80)
    print(f"Regla: {int(PORCENTAJE_DESCUENTO * 100)}% DTO en '{categoria_objetivo}' > ${umbral_precio:,.0f}")
    print("-" * 80)
    print(f"{'PRODUCTO':<26} | {'CATEGORÍA':<14} | {'PRECIO BASE':>12} | {'PRECIO FINAL':>12} | {'ESTADO'}")
    print("-" * 80)

    for fila in matriz_menu:
        nombre, categoria, base = fila[0], fila[1], fila[2]
        final = calcular_precio_final(categoria, base, categoria_objetivo, umbral_precio)
        estado = "Aplica 15% DTO" if final < base else "Sin descuento"
        print(f"{nombre:<26} | {categoria:<14} | ${base:>11,.0f} | ${final:>11,.0f} | {estado}")

    print("-" * 80)
    total, con_dto, ahorro = obtener_estadisticas(matriz_menu, categoria_objetivo, umbral_precio)
    print(f"Total ítems: {total} | Con promoción: {con_dto} | Ahorro total: ${ahorro:,.0f}")
    print("=" * 80)


def main():
    categoria_objetivo = "Plato Fuerte"
    umbral_precio = 30000.0

    menu_restaurante = [
        ["Bandeja Paisa Especial", "Plato Fuerte", 38000.0],
        ["Pechuga a la Plancha", "Plato Fuerte", 26000.0],
        ["Churrasco Argentino 300g", "Plato Fuerte", 45000.0],
        ["Salmón al Ajillo", "Plato Fuerte", 30000.0],
        ["Ceviche de Camarón", "Entrada", 32000.0],
        ["Empanadas Vallunas (x4)", "Entrada", 12000.0],
        ["Limonada de Coco", "Bebida", 9500.0],
        ["Cheesecake de Frutos", "Postre", 14000.0]
    ]

    while True:
        mostrar_reporte(menu_restaurante, categoria_objetivo, umbral_precio)
        print("\n--- MENÚ DE OPCIONES ---")
        print("1. Ver reporte actualizado")
        print("2. Agregar nuevo producto")
        print("3. Cambiar reglas de promoción")
        print("4. Salir")

        opcion = input("Seleccione una opción (1-4): ").strip()

        if opcion == "1":
            continue
        elif opcion == "2":
            agregar_producto(menu_restaurante)
        elif opcion == "3":
            print("\n--- NUEVA CONFIGURACIÓN ---")
            categoria_objetivo = leer_texto_no_vacio("Nueva categoría objetivo: ")
            umbral_precio = leer_numero_positivo("Nuevo umbral de precio ($): ")
            print("  [OK] Reglas actualizadas correctamente.")
        elif opcion == "4":
            print("\nSaliendo del sistema. ¡Hasta luego!")
            break
        else:
            print("\n  [!] Opción no válida. Intente nuevamente.")


if __name__ == "__main__":
    main()
