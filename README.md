# Embudo de eventos y experimento A/A/B

Análisis de los registros de una app de venta de alimentos: cómo avanzan los usuarios hacia la compra y si un cambio de tipografía en la app afectó su comportamiento.

## Qué hice

- **Preparación de datos:** carga de un archivo separado por tabulaciones, tipos de fecha y hora, duplicados y verificación de que ningún usuario esté en más de un grupo.
- **Periodo confiable:** los datos completos empiezan el 1 de agosto de 2019; el recorte elimina cerca de 1.16% de los eventos.
- **Embudo:** pantalla principal, ofertas, carrito y pago exitoso. La mayor pérdida está entre la pantalla principal y las ofertas, y cerca de 47% de los usuarios llega al pago.
- **Experimento A/A/B:** pruebas z de proporciones entre los dos grupos de control (246 y 247) y el grupo con la tipografía nueva (248), por evento y con el control combinado, ajustando el nivel de significancia por pruebas múltiples.

## Conclusión

El test A/A confirma que la partición de grupos está bien. No hay diferencias estadísticamente significativas entre la tipografía nueva y los controles, así que el cambio no tuvo un efecto medible en las conversiones.

## Cómo correrlo

```bash
pip install -r requirements.txt
jupyter notebook embudo_experimento_aab.ipynb
```

Datos: `data/logs_exp_us.csv`. Proyecto del bootcamp de análisis de datos de TripleTen.
