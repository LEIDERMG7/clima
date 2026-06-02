# App del Clima 🌤️

Aplicación del clima con interfaz gráfica construida en Python, usando la API gratuita de Open-Meteo.

## Características

- Clima actual: temperatura, sensación térmica, humedad, viento y precipitación
- Pronóstico para 7 días
- Selector de unidades: °C / °F
- Tema visual dinámico según el clima (soleado, lluvia, tormenta, nieve...)
- Historial de las últimas 30 consultas (persistente en `historial.json`)
- Sin API key necesaria

## Instalación

```bash
pip install -r requirements.txt
```

## Uso

```bash
python -m app.main
```

## Estructura

```
weather_app/
├── app/
│   ├── __init__.py
│   ├── main.py             # Punto de entrada
│   ├── gui.py              # Interfaz gráfica (tkinter)
│   ├── weather_service.py  # Lógica de API (geocodificación + clima)
│   ├── display.py          # Salida en consola
│   └── history.py          # Guardar/cargar historial
├── tests/
│   └── test_weather.py     # Pruebas unitarias (pytest)
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## Ejecutar pruebas

```bash
python -m pytest tests/
```
