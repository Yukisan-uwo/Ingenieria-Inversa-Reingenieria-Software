# Ingeniería inversa y reingeniería de software (Este apartado lo hice medianamente con Inteligencia Artificcial ya que solo es el consolidado de todo, para tomar en cuenta)

Práctica individual de Mantenimiento de Software de la Universidad Técnica Estatal de Quevedo (UTEQ).

El objetivo fue recuperar el código fuente de una aplicación Java compilada mediante JD-GUI, reconstruir su proyecto en Apache NetBeans y corregir el cálculo del IVA sin cambiar las demás operaciones de facturación.

## Problema identificado

En el método `calcular()` de la clase `Calculadora`, el IVA del 15 % se calculaba sobre el subtotal, sin considerar el descuento. Por ejemplo, con un subtotal de $500,00 y un descuento de $50,00, el impuesto era de $75,00 y el total de $525,00.

Se corrigió el cálculo utilizando la base imponible (subtotal menos descuento). Para ese mismo caso, el IVA correcto es de $67,50 y el total de $517,50.

```java
// Antes
BigDecimal bigDecimal5 = bigDecimal1.multiply(new BigDecimal("0.15"))
        .setScale(2, RoundingMode.HALF_UP);

// Después
BigDecimal bigDecimal5 = bigDecimal4.multiply(new BigDecimal("0.15"))
        .setScale(2, RoundingMode.HALF_UP);
```

Durante la reconstrucción también se corrigieron importaciones faltantes y referencias a variables recuperadas incorrectamente por el decompilador, conservando la interfaz y la lógica original.

## Estructura

- `AplicacionContable/`: proyecto Java con Ant para abrir, compilar y ejecutar en Apache NetBeans.
- `jar/`: archivo JAR corregido, listo para ejecutar.
- `evidencias/`: capturas del procedimiento, desde la ejecución original hasta la validación del nuevo JAR.

## Ejecución del proyecto, aqui pongo lo que use en si, por si hay algun problema de compatibilidad

1. Disponer de Apache NetBeans 32 con soporte Java y JDK 25, versión utilizada para compilar y generar el archivo JAR.
2. Abrir NetBeans y seleccionar **File > Open Project**.
3. Seleccionar la carpeta `AplicacionContable`.
4. Ejecutar **Clean and Build** y luego **Run Project**. La clase principal es `contable.Main`.

Para ejecutar el JAR desde la raíz del repositorio en PowerShell:

```powershell
java -jar .\jar\AplicacionContable-Corregida.jar
```

## Resultados de validación

| Prueba | Producto | Precio unitario | Cantidad | Subtotal | Descuento | Base imponible | IVA | Total |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| P01 | Monitor | $125,00 | 4 | $500,00 | $50,00 | $450,00 | $67,50 | $517,50 |
| P02 | Mouse | $50,00 | 4 | $200,00 | $10,00 | $190,00 | $28,50 | $218,50 |
| P03 | Teclado | $40,00 | 2 | $80,00 | $0,00 | $80,00 | $12,00 | $92,00 |

Los tres resultados obtenidos durante las pruebas coincidieron con los valores esperados. También se verificó que el JAR corregido se ejecuta de manera independiente de NetBeans.

## Evidencias

Las capturas se encuentran numeradas de E01 a E15 en la carpeta [evidencias](evidencias/).
