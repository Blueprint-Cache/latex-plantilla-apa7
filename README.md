# Plantilla LaTeX APA 7 / LaTeX APA 7 Template

# Español

## Descripción

Plantilla para la creación de documentos académicos en formato APA 7 utilizando LaTeX. Esta plantilla está especialmente diseñada para trabajos universitarios y cuenta con ejemplos prácticos de los elementos más comunes en documentos académicos.

## Características

- ✅ Formato APA 7 completo y actualizado
- ✅ Portada personalizable (separada en archivo independiente)
- ✅ Sistema de referencias bibliográficas con BibTeX
- ✅ Ejemplos de tablas (inline y con referencias)
- ✅ Ejemplos de tablas compatibles con APA 7
- ✅ Ejemplos de inserción de imágenes
- ✅ Índices automáticos de figuras y tablas
- ✅ Soporte completo para idioma español
- ✅ Márgenes y formato según estándares APA

## Estructura del Proyecto

```
template/
├── main.tex              # Documento principal
├── frontpage.tex         # Portada (personalizable)
├── references.bib        # Referencias bibliográficas
├── images/              # Carpeta para imágenes
└── README.md            # Este archivo
```

## Requisitos

- LaTeX distribution (TeX Live, MiKTeX, o MacTeX)
- Paquetes requeridos:
  - apa7
  - babel (spanish)
  - apacite
  - graphicx
  - float
  - natbib

## Uso

1. **Personalizar la portada**: Edita `frontpage.tex` con tu información
2. **Editar contenido**: Modifica `main.tex` con tu contenido
3. **Agregar referencias**: Añade tus fuentes en `references.bib`
4. **Compilar**: Ejecuta la siguiente secuencia:
   ```bash
   pdflatex main.tex
   bibtex main
   pdflatex main.tex
   pdflatex main.tex
   ```
   O complila el documento usando tu compliador de elección

## Ejemplos Incluidos

La plantilla incluye ejemplos de:

- **Tablas inline**: Tablas simples sin caption
- **Tablas con referencia**: Tablas numeradas con caption y label
- **Tablas APA 7**: Formato de tabla sin líneas verticales (estándar APA)
- **Figuras**: Inserción de imágenes con caption y referencias
- **Citas**: Uso del sistema de citación APA 7
- **Referencias múltiples**: Formato para múltiples autores en BibTeX

## Notas Importantes

- Las imágenes deben colocarse en la carpeta `images/`
- Los títulos de figuras van en itálica y alineados a la izquierda
- Las tablas APA 7 no usan líneas verticales
- En BibTeX, usa `and` para separar múltiples autores

## Licencia

@COPYLEFT - Modificada a partir de plantilla por Isaac Palma Medina
