# Fake Store API Performance Test with JMeter

Prueba de performance desarrollada con **Apache JMeter** para evaluar el endpoint:

```http
GET https://fakestoreapi.com/products/{ID}
```

El servicio permite consultar productos con IDs del `1` al `19`.

## Objetivo

Evaluar el comportamiento del servicio bajo carga, midiendo:

- tiempos de respuesta;
- throughput;
- tasa de errores;
- percentiles P90, P95 y P99;
- estabilidad durante carga sostenida;
- posibles cuellos de botella.

## Herramientas

- Apache JMeter 5.6.3
- Java 17 o superior
- Ultimate Thread Group
- CSV Data Set Config
- Assertions
- HTML Dashboard Report

## Estructura

```
.
├── data/
│   └── product-ids.csv
├── docs/
├── reports/
├── results/
├── test-plan/
│   └── Smoke Test - Product Service.jmx
├── .gitignore
└── README.md
```

## Datos de prueba

Los IDs son leídos dinámicamente desde:

```text
data/product-ids.csv
```

Contenido:

```csv
productId
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
```

La variable utilizada por JMeter es:

```text
${productId}
```

## Escenario de carga

El escenario final utiliza `Ultimate Thread Group`.

| Fase | Duración | Usuarios |
|---|---:|---:|
| Ramp-up | 100 segundos | 0 a 100 |
| Carga sostenida | 1500 segundos | 100 |
| Ramp-down | 100 segundos | 100 a 0 |

Duración total:

```text
28 minutos y 20 segundos
```

Configuración:

```text
Start Threads Count: 100
Initial Delay: 0
Start-up Time: 100
Hold Load For: 1500
Shutdown Time: 100
```

## Startup delay

Cada usuario virtual espera una sola vez entre `4` y `8` segundos antes de realizar su primera solicitud.

Componentes:

```text
Once Only Controller
└── Uniform Random Timer
```

Configuración:

```text
Constant Delay Offset: 4000 ms
Random Delay Maximum: 4000 ms
```

## Request

```http
GET https://fakestoreapi.com/products/${productId}
```

Configuración:

```text
Protocol: https
Server Name: fakestoreapi.com
Method: GET
Path: /products/${productId}
```

## Validaciones

Cada solicitud valida:

- código HTTP `200`;
- header `Content-Type` con `application/json`;
- valor `$.id` igual a `${productId}`;
- tiempo de respuesta menor de `2000 ms`.

## Prueba corta de validación

Para una ejecución rápida puede usarse:

| Campo | Valor |
|---|---:|
| Usuarios | 20 |
| Ramp-up | 20 segundos |
| Carga sostenida | 120 segundos |
| Ramp-down | 20 segundos |

Duración aproximada:

```text
2 minutos y 40 segundos
```

Esta corrida sirve para validar el funcionamiento, pero no reemplaza la prueba completa.

## Requisitos

Verificar Java:

```powershell
java -version
```

Verificar JMeter:

```powershell
jmeter --version
```

Si JMeter no está agregado al PATH:

```powershell
& "C:\Users\migue\Desktop\apache-jmeter-5.6.3\bin\jmeter.bat" --version
```

## Ejecución

Desde la raíz del proyecto:

```powershell
cd "C:\Users\migue\Documents\GitHub\API-Perfomance-Test-Tienda-Falsa"
```

Eliminar resultados anteriores:

```powershell
Remove-Item "results\results.jtl" -ErrorAction SilentlyContinue
Remove-Item "reports\html" -Recurse -Force -ErrorAction SilentlyContinue
```

Ejecutar:

```powershell
& "C:\Users\migue\Desktop\apache-jmeter-5.6.3\bin\jmeter.bat" -n `
  -t "test-plan\Smoke Test - Product Service.jmx" `
  -l "results\results.jtl" `
  -e `
  -o "reports\html"
```

## Reporte HTML

Después de ejecutar la prueba, abrir:

```text
reports/html/index.html
```

En PowerShell:

```powershell
Start-Process "reports\html\index.html"
```

El reporte incluye:

- total de solicitudes;
- promedio;
- mediana;
- P90;
- P95;
- P99;
- máximo;
- throughput;
- tasa de errores;
- usuarios activos;
- códigos de respuesta;
- latencia.

## Métricas principales

| Métrica | Descripción |
|---|---|
| Average | Tiempo promedio |
| Median | Mediana |
| P90 | 90% de las solicitudes respondió por debajo de este valor |
| P95 | 95% respondió por debajo de este valor |
| P99 | 99% respondió por debajo de este valor |
| Throughput | Solicitudes procesadas por segundo |
| Error % | Porcentaje de solicitudes fallidas |
| Max | Mayor tiempo registrado |

## Criterios de aceptación propuestos

| Métrica | Criterio |
|---|---|
| Código HTTP | 200 |
| Error rate | Menor de 1% |
| P95 | Menor de 1000 ms |
| P99 | Menor de 2000 ms |
| Tiempo máximo por assertion | Menor de 2000 ms |

## Posibles cuellos de botella

- crecimiento sostenido del P95 y P99;
- throughput que deja de crecer al aumentar usuarios;
- errores HTTP 429;
- errores 5xx;
- timeouts;
- degradación durante los 25 minutos;
- diferencia amplia entre promedio y P99.

Sin métricas internas del servidor no es posible atribuir una causa definitiva.

## Recomendaciones

- implementar caché;
- optimizar consultas;
- revisar índices;
- ajustar pools de conexiones;
- aplicar escalamiento horizontal;
- revisar CPU y memoria;
- implementar observabilidad;
- analizar logs y trazas;
- revisar rate limiting;
- repetir la prueba varias veces;
- ejecutar en un ambiente controlado.

## Limitaciones

`fakestoreapi.com` es un servicio público de terceros. Los resultados pueden verse afectados por:

- conexión a Internet;
- ubicación del generador de carga;
- tráfico externo;
- rate limiting;
- mantenimiento;
- latencia de red;
- infraestructura desconocida.

Por esta razón, los resultados representan una prueba de caja negra.

## Buenas prácticas aplicadas

- datos externos mediante CSV;
- smoke test separado;
- assertions funcionales;
- startup delay por usuario;
- carga progresiva;
- ejecución no-GUI;
- reporte HTML;
- listeners gráficos desactivados durante carga;
- documentación reproducible.

## Autor

Miguel Albuquerque