# DM-32UV Firmware a Medida

[English](README.en.md) · [中文](README.zh.md) · **[Manual de instalación](docs/installation.md)** · **[Manual de uso](docs/manual.md)**

Firmware abierto para el **Baofeng DM-32 / DM-32UV** (SoC **HR_C7000** = CPU CK803S + módem DMR + códec de audio),
basado en el proyecto **[OpenDMR](https://github.com/va3bpf/OpenDMR)** de Junqiang Shi (VA3BPF / BG8AM). Esta
variante le agrega un **framework de módulos a medida**: cada función no básica se puede prender o apagar al
compilar, con su propia bandera, para armar un firmware más chico o más grande según lo que cada uno necesite.

El código es público: uso y modificación libres para fines no comerciales; uso comercial necesita el permiso del
autor (ver "Licencias" más abajo y en `README.en.md`).

## Qué le suma esto a OpenDMR

Todo lo que no es básico (DMR/FM) tiene su propia bandera de `make`, apagable sin tocar código:

| Bandera | Qué saca si está en `0` |
| --- | --- |
| `M17` | Modo digital M17 |
| `DSTAR` | D-STAR |
| `DATOS` | ACARS / VDL2 / POCSAG |
| `TIER3` | DMR Tier III (troncal) |
| `MAPAS` | Mapas en pantalla |
| `P25` | P25 fase 1 (grupal) |
| `NXDN` | NXDN48 |
| `YSF` | System Fusion |
| `GPS` | GPS y balizas APRS por GPS |
| `SATELITES` | Paso de satélites de radioaficionado |

Más una sección de **juegos**, apagada de fábrica (`JUEGOS=0`), cada uno programado de cero para este firmware
(sin copiar ningún juego de terceros):

| Bandera | Juego |
| --- | --- |
| `JUEGOS` | Bandera maestra: sin esta en `1`, ningún juego entra |
| `SNAKE` | Snake |
| `PACMAN` | Pac-Man (laberinto propio, no el de la Pac-Man original) |
| `TETRIS` | Tetris |

**Ojo:** los tres juegos juntos no entran en la RAM si además se compila con algún `DEBUG=` (son builds de
diagnóstico para desarrollo, no para uso normal) — si hace falta diagnóstico, sacar algún juego primero.

Lo que **no** está acá: la rama `PRIVADO=1` del firmware original (Capacity Plus + P25 fase 2) es solo para la
radio personal de quien mantiene este repo y no se publica, por los términos de esa parte del código.

## Compilar

```
make clean && make                              # como el firmware de siempre (valores de fábrica)
make clean && make M17=1 DSTAR=1 JUEGOS=1       # agrega M17, D-STAR y los tres juegos
make clean && make DATOS=0 TIER3=0 GPS=0        # un firmware más chico, sin esas tres cosas
```

Si no tenés el compilador (`csky-gnu`) instalado, `tools/toolchain/instalar.sh` (Linux) o `instalar.ps1`
(Windows) lo bajan de la Release oficial de OpenDMR y compilan con las banderas que les pases:

```
tools/toolchain/instalar.sh JUEGOS=1 SNAKE=1 PACMAN=0 TETRIS=0
```

`make check-configs` compila una batería de combinaciones y avisa si alguna no entra en la RAM disponible.

## Licencias

Cada archivo lleva su licencia en la cabecera. La mayoría es la licencia de OpenDMR/OpenGD77 (uso y modificación
libres, no comercial sin permiso del autor); FreeRTOS (`src/freertos/`) es MIT; las fuentes (`tools/fonts/ttf/`)
son SIL Open Font License 1.1. Ver "Licences" en `README.en.md` para el detalle completo.
