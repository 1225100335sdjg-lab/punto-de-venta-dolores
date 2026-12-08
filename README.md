# Punto de Venta Dolores

**Alumna:** Daniela  
**Profesor:** Barrientos  
**Materia:** Desarrollo Móvil Integral

Punto de venta para la nevería de Dolores Hidalgo hecho con **Flutter + SQLite** siguiendo TDD (primero la prueba, luego el código).

- El dinero se guarda en **centavos enteros** (nada de `double`).
- Calcula total, **IVA 16 % incluido** y **cambio**.
- Descuenta el inventario con una **transacción** (todo o nada).
- Corte del día y alerta de bajo inventario.

## Estructura

```
lib/
  dominio/       dinero, producto, carrito, venta, excepciones (Dart puro)
  datos/         base_datos, repositorio_productos, repositorio_ventas (SQLite)
  presentacion/  caja_viewmodel, pantalla_caja
  main.dart
test/
  dominio_test.dart   datos_test.dart
```

**Pruebas:** 19 en verde (incluye los retos "para ti" del manual).

## Cómo correrlo

```bash
flutter pub get
flutter test      # corre las pruebas
flutter run       # abre la app
```

Prueba manual: toca "Nieve de limón" dos veces, escribe 100 en "Paga con $" y toca Cobrar. Debe salir "Cambio: $50.00" y las existencias bajan de 40 a 38.

## Cómo subirlo a GitHub

Dentro de esta carpeta:

```bash
git init
git add .
git commit -m "Primera versión"
git branch -M main
git remote add origin https://github.com/1225100392cgvr-cell/punto-de-venta-dolores.git
git push -u origin main
```
