# Relojes y horas · Planificador de ciclos · ARA 3710

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planifica ciclos en días de reloj desde tu período y duración del ciclo: ciclos completos, total con margen, día del año final y semanas (sin sincronización de calendario en vivo).** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planifica ciclos en días de reloj desde tu período y duración del ciclo: ciclos completos, total con margen, día del año final y semanas (sin sincronización de calendario en vivo). La demo es offline y determinista: misma entrada, misma salida, siempre.

- El período y el ciclo son tus números: la herramienta calcula, no sincroniza calendarios.
- Los días de margen son parte del plan, no un fallo; presupuéstalos con honestidad.
- El día del año final aquí es un conteo corrido; usa la herramienta de desplazamiento para una fecha real.
- El ritmo intenso multiplica el período; elige la variante antes de confiar en el total.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:37100> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Período (días, tu número)** = `30.0`
- **Duración del ciclo (días)** = `1.0`
- **Margen (días)** = `3.0`
- **Día del año inicial (1-366)** = `15.0`

Salidas:

- **Ciclos completos en el período**: `30.0`
- **Total con margen (días)**: `33.0`
- **Día del año final (conteo)**: `48.0`
- **Semanas totales**: `4.71`

```console
$ ./bin/ara3710 demo
Clocks & Hours Cycle Planner
{"agent": "ara3710", "name": "Clocks & Hours Cycle Planner", "inputs": [30.0, 1.0, 3.0, 15.0], "result": [30.0, 33.0, 48.0, 4.71]}
$ ./bin/ara3710 calculate 30.0 1.0 3.0 15.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3710","port":37100}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no reloj en vivo: este agente no tiene sincronización de calendario, base de zonas horarias ni datos en vivo: cada período, ciclo, zona y hora es un número que escribes, y la demo usa fechas fijas (día del año inicial 15, hora 9) para resultados deterministas sin conexión. El cálculo de fechas es conteo gregoriano proléptico en el modelo declarado; feriados reales, horario de verano, calendarios históricos y astronomía piden fuentes oficiales.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (37xx · Time, Calendars & Cycles).
