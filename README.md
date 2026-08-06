# RPG1

Repertorio del campo 🎮 **Juego, mundos y personajes** del sistema de Yiyo.

## Estado honesto (2026-08-06)

🌫️ **Niebla.** Hoy este repo tiene este archivo y nada más. Está declarado así a
propósito: el mapa no miente (regla de oro 3 de `Raphael.0.1.v`).

Lo medido: el Cerebro Global leyó los tres repertorios de Yiyo y contó **52 papeles**.
De esos, **1 es de RPG1** — este. En el mapa de relaciones figura como *isla*: existe,
pero todavía nadie lo nombra.

## Para qué está reservado

El campo del juego: mundos, personajes, aldeanos, reglas de un RPG. Sus vecinos vivos
hoy están en `Raphael.0.1.v` (el mapa del juego, el vault semilla con narrativa y
diseño de videojuegos) y en la PC de Yiyo (`reino.db`: 1.011 aldeanos en 36 pueblos).

## Cómo se conecta al cerebro de Yiyo

Este repo se une automáticamente al resto cuando corre el unificador:

```bat
python cerebro-global\unificador.py unificar --fuentes "%USERPROFILE%\Raphael.0.1.v,%USERPROFILE%\RPG1,%USERPROFILE%\Voznota" --salida "%USERPROFILE%\RaphaelVault\revision-ai\cerebro-global"
```

Todo lo que se escriba acá entra al RAG local y la AI de Yiyo puede recordarlo.
Motor y doctrina: [`Raphael.0.1.v/cerebro-global/`](https://github.com/roxassgats-ship-it/Raphael.0.1.v)
y `docs/11-MODO-CEO.md`.

## La decisión pendiente (le toca a Yiyo)

O este repo se llena, o se archiva sin culpa. Un repertorio vacío no es un fracaso:
es ruido en el organigrama hasta que alguien decide qué es.
