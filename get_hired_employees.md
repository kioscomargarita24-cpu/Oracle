# `get_hired_employees`

Procedimiento almacenado en PL/SQL que cuenta la cantidad de empleados contratados dentro de un rango de años determinado.

## Descripción

El procedimiento recibe un año de inicio y un año de finalización, valida que el rango sea coherente y, de ser así, calcula cuántos empleados de la tabla `employees` fueron contratados (`hire_date`) dentro de ese rango de años. El resultado se imprime por consola mediante `dbms_output.put_line`.

## Firma

```sql
PROCEDURE get_hired_employees(
    p_start_year IN NUMBER,
    p_end_year   IN NUMBER
)
```

## Parámetros

| Parámetro       | Tipo   | Modo | Descripción                                    |
|-----------------|--------|------|-------------------------------------------------|
| `p_start_year`  | NUMBER | IN   | Año de inicio del rango de búsqueda.            |
| `p_end_year`    | NUMBER | IN   | Año de finalización del rango de búsqueda.      |

## Variables internas

| Variable  | Tipo   | Descripción                                                        |
|-----------|--------|---------------------------------------------------------------------|
| `v_count` | NUMBER | Almacena la cantidad de empleados contratados dentro del rango.    |

## Lógica del procedimiento

1. Valida que `p_start_year` no sea mayor que `p_end_year`.
   - Si la validación falla, imprime un mensaje de error y finaliza sin consultar la base de datos.
2. Si la validación es correcta, ejecuta un `SELECT COUNT(*)` sobre la tabla `employees`, filtrando por los registros cuya columna `hire_date` tenga un año (extraído con `EXTRACT(YEAR FROM hire_date)`) comprendido entre `p_start_year` y `p_end_year` (ambos inclusive).
3. Imprime el resultado del conteo (`v_count`) por consola.

## Código fuente

```sql
CREATE OR REPLACE PROCEDURE get_hired_employees(
    p_start_year IN NUMBER,
    p_end_year   IN NUMBER
) IS
    v_count NUMBER;
BEGIN
    IF (p_start_year > p_end_year) THEN
        dbms_output.put_line('El año de inicio no puede ser mayor al año de finalización');
    ELSE
        SELECT COUNT(*)
          INTO v_count
          FROM employees
         WHERE EXTRACT(YEAR FROM hire_date) BETWEEN p_start_year AND p_end_year;

        dbms_output.put_line(v_count);
    END IF;
END get_hired_employees;
/
```

## Requisitos previos

- Tener acceso a una tabla `employees` que contenga, como mínimo, la columna `hire_date` de tipo `DATE`.
- Permisos de ejecución (`EXECUTE`) sobre el procedimiento y de `SELECT` sobre la tabla `employees`.
- Tener habilitada la salida de servidor en el cliente para poder ver el resultado impreso:

```sql
SET SERVEROUTPUT ON;
```

## Ejemplo de uso

```sql
SET SERVEROUTPUT ON;

BEGIN
    get_hired_employees(2018, 2022);
END;
/
```

**Salida esperada** (ejemplo): cantidad de empleados contratados entre 2018 y 2022, impresa en consola.

### Caso con rango inválido

```sql
BEGIN
    get_hired_employees(2023, 2018);
END;
/
```

**Salida esperada:**
```
El año de inicio no puede ser mayor al año de finalización
```

## Consideraciones y posibles mejoras

- **Manejo de errores**: actualmente no existe una sección `EXCEPTION` para capturar errores inesperados (por ejemplo, si la tabla `employees` no existe o hay un problema de permisos). Se recomienda agregar un bloque `EXCEPTION WHEN OTHERS THEN` para un manejo más robusto.
- **Parámetro de salida**: el procedimiento imprime el resultado con `dbms_output.put_line`, lo cual es útil para pruebas manuales pero no permite reutilizar el valor desde otro bloque PL/SQL o aplicación. Se podría agregar un parámetro `OUT NUMBER` para devolver `v_count` en lugar de (o además de) imprimirlo.
- **Rendimiento**: usar `EXTRACT(YEAR FROM hire_date)` sobre la columna puede impedir el uso de índices sobre `hire_date`. Una alternativa más eficiente sería filtrar por rango de fechas:
  ```sql
  WHERE hire_date >= TO_DATE(p_start_year || '-01-01', 'YYYY-MM-DD')
    AND hire_date <  TO_DATE((p_end_year + 1) || '-01-01', 'YYYY-MM-DD')
  ```
- **Validación de parámetros nulos**: no se valida si `p_start_year` o `p_end_year` son `NULL`, lo que podría generar resultados inesperados.

## Historial de cambios

| Versión | Fecha       | Descripción            |
|---------|-------------|-------------------------|
| 1.0     | -           | Versión inicial documentada. |
