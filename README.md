# Web Scraping Alkomprar - Selenium & CI/CD

![CI-CD Alkomprar Scraping](https://github.com/Davidcalle77/alkomprar-scraping-selenium/actions/workflows/ci-cd.yml/badge.svg)

Proyecto académico que extrae de forma automática el nombre, el precio actual, el precio anterior y el descuento del **Celular Samsung Galaxy A27 256 GB 5G Negro** en [Alkomprar](https://www.alkomprar.com), guarda el resultado en un archivo JSON y lo publica en una página web. Las pruebas, la ejecución del raspador y el despliegue se hacen con **GitHub Actions**.

- **Sitio publicado:** https://davidcalle77.github.io/alkomprar-scraping-selenium/
- **Producto analizado:** [ficha en Alkomprar](https://www.alkomprar.com/celular-samsung-galaxy-a27-256gb-5g-negro/p/8806099361082)

## Introducción

Los precios de una tienda en línea cambian con frecuencia. Este proyecto automatiza su consulta con Python y Selenium, muestra el último dato en una aplicación web sencilla y usa un pipeline de CI/CD para que todo se pruebe y se publique sin intervención manual.

## Estructura del proyecto

```text
.
├── .github/workflows/ci-cd.yml   # pipeline de CI/CD
├── docs/
│   ├── index.html                # aplicación web que se despliega
│   └── datos.json                # datos generados por el raspador
├── notebooks/                    # cuadernos de análisis explicativos (Google Colab)
├── scraper/
│   ├── extractor.py              # extrae nombre y precios de la ficha
│   ├── precios.py                # convierte "$1.079.050" en número
│   └── main.py                   # abre Chrome, extrae y guarda el JSON
├── tests/test_scraper.py         # pruebas con pytest
├── requirements.txt              # dependencias
└── README.md
```

## Instalación

Requisitos: Python 3.10 o superior y Google Chrome instalado.

```bash
git clone https://github.com/Davidcalle77/alkomprar-scraping-selenium.git
cd alkomprar-scraping-selenium
python -m venv .venv
.venv\Scripts\activate        # en Linux o macOS: source .venv/bin/activate
pip install -r requirements.txt
```

## Uso

Ejecutar el raspador (genera `docs/datos.json`):

```bash
python -m scraper.main
```

Ejecutar las pruebas:

```bash
python -m pytest
```

Ver la página en local: abrir `docs/index.html` con un servidor sencillo, por ejemplo `python -m http.server -d docs`, y entrar a `http://localhost:8000`.

## Automatización (GitHub Actions)

El archivo `.github/workflows/ci-cd.yml` define el workflow **CI-CD Alkomprar Scraping**.

| Evento                          | Qué pasa                                                             |
| ------------------------------- | --------------------------------------------------------------------- |
| `push` a `main`             | Se prueban los cambios y se despliega                                 |
| `pull_request` hacia `main` | Solo se prueban los cambios, no se despliega                          |
| `schedule` (`0 12 * * *`)   | Cada día a las 7:00 a. m. (hora de Colombia) se actualizan los datos |
| `workflow_dispatch`           | Ejecución manual desde la pestaña Actions                           |

**Job `test` (integración continua):** corre en `ubuntu-latest` con Python 3.10, 3.11 y 3.12 (matriz). Descarga el código, instala `requirements.txt` y ejecuta `python -m pytest` con `PYTHONPATH: .`.

**Job `deploy` (entrega continua):** solo corre si `test` pasó y el evento no es un pull request. Instala dependencias, ejecuta `python -m scraper.main`, empaqueta la carpeta `docs` y la publica en GitHub Pages.

## Despliegue

- **Servicio:** GitHub Pages, publicado con el flujo de GitHub Actions (Settings → Pages → Source: *GitHub Actions*).
- **Entorno:** `github-pages`, con permisos `pages: write` e `id-token: write`.
- **Variables de entorno:** `PYTHONPATH=.`. No se usan secretos.
- **Carpeta publicada:** `docs/`.
- **URL:** https://davidcalle77.github.io/alkomprar-scraping-selenium/

## Flujo de trabajo con Git

Cada cambio se hace en una rama (`docs/...`, `fix/...`, `feature/...`), se sube con un commit descriptivo y entra a `main` mediante un pull request con las verificaciones en verde.

## Limitaciones

- La calificación y las opiniones del producto no se obtienen, porque la ficha no las incluye en sus datos estructurados.
- Cada ejecución reemplaza el dato anterior; no se guarda historial.
- Si Alkomprar cambia la estructura de su página, hay que ajustar `scraper/extractor.py`.

## Uso responsable

Proyecto con fines académicos. Consulta una sola ficha una vez al día. Antes de raspar un sitio conviene revisar sus términos de uso y su archivo `robots.txt`.

## Autores

Juan David Calle Correa - Edinson Mena Arroyo, estudiantes de Ingeniería de Software y Datos. 2026 - 2
