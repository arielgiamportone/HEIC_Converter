<p align="center"><img src="assets/banner.webp" alt="HEIC to JPG/PNG converter" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/-Learning%20project%202025-0b1120?style=flat-square" alt="Learning project 2025"> <img src="https://img.shields.io/badge/license-MIT-22d3ee?style=flat-square&labelColor=0b1120" alt="License"></p>
<p align="center"><a href="#english">English</a> · <a href="#español">Español</a></p>

## English

# HEIC to JPG/PNG converter

> **Learning project (2025).** Kept as a record of how I learned. It is not maintained; see my [current work](https://arielgiamportone.github.io/en/).

A Streamlit web app that converts HEIC photos to JPG or PNG. The user uploads a ZIP with HEIC files, chooses the format and JPG quality, and downloads a ZIP with the converted images. The conversion logic lives in a small HeicConverter class.

### What it does

- ZIP upload with a 200 MB limit and extraction to a temporary folder
- Recursive conversion with pillow-heif and Pillow (RGB conversion for JPG)
- Options for output format, JPG quality and deleting the originals
- Converted files packed into a downloadable ZIP

### Stack

`streamlit` · `pillow` · `pillow-heif`

### Run it

```bash
pip install -r requirements.txt
streamlit run app.py
```

### Notes and limitations

No tests. With 'delete originals' off, the counter logic reports files as skipped.

## Español

# Conversor de HEIC a JPG/PNG

> **Proyecto de aprendizaje (2025).** Lo conservo como registro de cómo aprendí. No se mantiene; mi [trabajo actual](https://arielgiamportone.github.io/) está en el portfolio.

Aplicación web en Streamlit que convierte fotos HEIC a JPG o PNG. El usuario sube un ZIP con ficheros HEIC, elige el formato y la calidad JPG y descarga un ZIP con las imágenes convertidas. La lógica de conversión está en una pequeña clase HeicConverter.

### Qué hace

- Subida de ZIP con límite de 200 MB y extracción a una carpeta temporal
- Conversión recursiva con pillow-heif y Pillow (paso a RGB para JPG)
- Opciones de formato de salida, calidad JPG y borrado de originales
- Empaquetado de los ficheros convertidos en un ZIP descargable

### Tecnologías

`streamlit` · `pillow` · `pillow-heif`

### Cómo ejecutarlo

```bash
pip install -r requirements.txt
streamlit run app.py
```

### Notas y limitaciones

Sin pruebas. Con «eliminar originales» desactivado, la lógica del contador cuenta los ficheros como omitidos.

---

<p align="center"><sub>Ariel Luján Giamportone · <a href="https://arielgiamportone.github.io">arielgiamportone.github.io</a> · MIT</sub></p>
