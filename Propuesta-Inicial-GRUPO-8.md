![](https://github.com/djrodriguezc1/Analisis-geoquimico-de-suelos-usando-metodos-no-supervisados/blob/main/suelos_peru.png)

# Análisis de muestreos geoquímicos de suelos superficiales usando métodos no supervisados de aprendizaje automático como estrategia para la prospección de yacimientos minerales en Perú.

### Integrantes: 

**Diana Urbano**

**Edinson Fernandez**

**Daren Rodríguez**

# Resumen

Entre el año 2000 al 2019 se realizaron muestreos geoquímicos en diferentes regiones del Perú, de los cuales se toma una base de datos que corresponde a 536 muestras geoquímicas de suelos superficiales en las que se determinaron concentraciones de 58 elementos químicos y 11 óxidos mayores. 
Con este estudio se pretende usar herramientas de aprendizaje automático no supervisado, como análisis de componentes principales y conglomerados aglomerativos para generar agrupaciones de elementos indicadores “pathfinders” asociados a yacimientos minerales de interés como: Oro, Plata, Cobre entre otros. Estas agrupaciones facilitan la delimitación de nuevas zonas de prospección minera o nuevos “Target” que puedan ser visualizadas espacialmente y tener una idea de la abundancia, la posible distribución o migración de elementos asociados a minerales que facilitan la detección de yacimientos metálicos.

> Base de datos original

La información se encuentra disponible para libre descarga por el Instituto Geológico, Minero y Metalúrgico de Perú en su plataforma GEOCATMIN y pertenecen a la serie B Prospección Geoquímica del Perú.
El archivo 2_BD_Geoquímica de Suelos.rar corresponde a 4 documentos de Excel con muestras de suelo superficial y suelo profundo en Perú. Para los fines de este trabajo se unificaron los Excel de suelos superficiales en un solo documento y usando solamente la información del laboratorio INGEMMET.
Enlaces de descarga: 
https://www.gob.pe/institucion/ingemmet/informes-publicaciones/1423546-base-de-datos-de-geoquimica

* [Archivos base de datos original](https://github.com/djrodriguezc1/Analisis-geoquimico-de-suelos-usando-metodos-no-supervisados/blob/main/2_BD_Geoqu%C3%ADmica%20de%20Suelos.rar.rar)

> Base de datos luego del proceso de limpieza

La base de datos unificada de suelos superficiales contiene inicialmente 540 registros que posteriormente luego de la limpieza se reducen a 536 registros de muestras.

* [Base de datos con limpieza de datos(Excel)](https://github.com/djrodriguezc1/Analisis-geoquimico-de-suelos-usando-metodos-no-supervisados/blob/main/suelos_peru.xlsx)

> Mapa web con las 536 muestras geoquímicas de suelos

[Mapa web 536 muestras](https://djrodriguezc1.github.io/Mapa-geoquimico-suelos-Per-/)

> Codigo con exploraciòn de datos preliminar

[Codigo preliminar](https://github.com/djrodriguezc1/Analisis-geoquimico-de-suelos-usando-metodos-no-supervisados/blob/main/suelos_p.ipynb)

> Propuesta Inicial GRUPO 8

[Propuesta inicial grupo 8 (pdf)](https://github.com/djrodriguezc1/Analisis-geoquimico-de-suelos-usando-metodos-no-supervisados/blob/main/Propuesta_inicial_grupo8.pdf)