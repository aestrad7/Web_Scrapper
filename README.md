# web-scraper

Scraper sencillo con Selenium (Python) que automatiza la descarga de reportes desde el catálogo de SLB Interact.

## Qué hace

El notebook `slb_interact_descarga_reportes.ipynb` (antes `Untitled.ipynb`):

1. Abre `https://interact.slb.com/catalog/entry_show.aspx?id=11097544` (SLB Interact, catálogo) en Chrome en modo incógnito.
2. Inicia sesión en el sitio (campos `uid` y `pwd`). **Requiere una cuenta propia.**
3. Espera a que cargue la tabla `dataTable1` y recorre sus filas (de la 4 a la 99), pulsando el enlace de la 4.ª columna (nombre del reporte) de cada una.
4. Cierra el navegador.

Campos extraídos: no extrae texto a estructuras de datos; solo hace clic en el enlace del nombre de cada reporte (columna 4 de `dataTable1`) para descargarlo, de modo que el "dato" son los archivos de reporte que descarga el navegador.

## Cómo ejecutarlo

```bash
nix develop            # entorno con python, uv, jupyterlab, firefox y geckodriver
uv venv && uv pip install -r requirements.txt
jupyter lab slb_interact_descarga_reportes.ipynb
```

Ejecuta las celdas en orden. Notas:

- El notebook usa `webdriver.Chrome`; el entorno nix provee Firefox + geckodriver. Para usar Firefox, cambia `ChromeOptions`/`Chrome` por `FirefoxOptions`/`Firefox` (o instala Chrome y chromedriver por tu cuenta).
- Usa `find_element_by_xpath`, API eliminada en Selenium 4; con versiones recientes hay que cambiarlo a `driver.find_element(By.XPATH, ...)`.
- **Credenciales:** el notebook tiene usuario y contraseña escritos en las celdas. Se recomienda sustituirlos por variables de entorno (p. ej. `os.environ["SLB_USER"]`) y rotar esa contraseña, ya que está en el historial de git.
- Respeta los términos de uso del sitio y no lances descargas masivas.
