[problema_2_sharon_martinez.py](https://github.com/user-attachments/files/35690657/problema_2_sharon_martinez.py)[Uploading problema_# ==============================================================================
# Curso: Fundamentos de Programación (213022) - UNAD
# Fase 5: Evaluación Final POA
# Estudiante: Sharon Martinez
# Problema 2: Gestión de promociones en el menú de un restaurante
# ==============================================================================

def calcular_precio_final(producto, categoria_objetivo, umbral_precio, porcentaje_descuento):
    """
    Calcula el precio final de un producto aplicando un descuento si cumple
    con la categoría objetivo y supera el umbral de precio establecido.
    
    Parámetros:
    - producto (lista): [Nombre del producto, Categoría, Precio base]
    - categoria_objetivo (str): Categoría a la que se aplica la promoción.
    - umbral_precio (float): Precio mínimo para ser elegible al descuento.
    - porcentaje_descuento (float): Descuento a aplicar (ej: 0.15 para 15%).
    
    Retorna:
    - tuple: (Nombre, Precio base, Precio final)
    """
    nombre = producto[0]
    categoria = producto[1]
    precio_base = producto[2]
    
    # Lógica de negocio: Descuento del 15% si cumple ambas condiciones
    if categoria == categoria_objetivo and precio_base > umbral_precio:
        precio_final = precio_base * (1 - porcentaje_descuento)
    else:
        precio_final = precio_base
        
    return nombre, precio_base, precio_final


def main():
    # 1. Datos iniciales: Matriz con al menos 6 productos de diferentes categorías
    # Formato: [Nombre del producto, Categoría, Precio base]
    menu_restaurante = [
        ["Hamburguesa Clásica", "Comida Rápida", 25000],
        ["Gaseosa 500ml", "Bebidas", 5000],
        ["Jugo Natural de Frutas", "Bebidas", 18000],
        ["Ensalada César", "Entradas", 22000],
        ["Pizza Familiar", "Comida Italiana", 45000],
        ["Café Americano", "Bebidas", 4000],
        ["Smoothie de Frutos Rojos", "Bebidas", 15000]
    ]
    
    # Definición de las reglas de la promoción
    categoria_objetivo = "Bebidas"
    umbral_precio = 10000  # Solo aplica a bebidas que cuesten más de $10.000
    descuento = 0.15       # 15% de descuento
    
    print("=" * 75)
    print(" INFORME DE PROMOCIONES DEL RESTAURANTE")
    print(f" Promoción: {int(descuento*100)}% de descuento en {categoria_objetivo} con precio > ${umbral_precio}")
    print("=" * 75)
    print(f"{'NOMBRE DEL PRODUCTO':<30} | {'PRECIO BASE':<12} | {'PRECIO FINAL':<12}")
    print("-" * 75)
    
    # 2. Procesamiento y 3. Salida: Recorrer la matriz y mostrar resultados
    for producto in menu_restaurante:
        nombre, precio_base, precio_final = calcular_precio_final(
            producto, 
            categoria_objetivo, 
            umbral_precio, 
            descuento
        )
        
        # Formateo de salida para que se vea alineado y con dos decimales
        print(f"{nombre:<30} | ${precio_base:<11.2f} | ${precio_final:<11.2f}")
        
    print("=" * 75)
    print(" Proceso finalizado exitosamente.")
    print("=" * 75)

# Ejecución del programa
if __name__ == "__main__":
    main()2_sharon_martinez.py…]()
