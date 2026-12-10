# Guion de la demostración — Fetal Medical Bolivia

Imágenes para demostrar el análisis de ecografías con IA y el **filtro de
entrada**, que revisa la imagen antes de analizarla. Hay ecografías normales
que se analizan y ecografías borrosas, pixeladas o equivocadas que se
rechazan, tanto de **obstetricia** como de **ginecología**.

Las ecografías normales (01–09) salen de los conjuntos de **prueba** de bases
públicas: las redes no las vieron al entrenar. Las borrosas y pixeladas (A, B,
K, L, M) son esas mismas imágenes, dañadas a propósito.

---

## Pasos

Las imágenes 01–09 están en `demo/`; las A–M, en `demo/10_pruebas_de_rechazo/`.

Ingrese con la cuenta del **médico**: correo, contraseña y el código de 6
dígitos de la aplicación autenticadora del celular. Luego abra
**Análisis CNN (IA)**.

### 1. Obstetricia: imágenes que SÍ se analizan
Pestaña **«Ecografía»**. Suba la imagen, escriba el tamaño de píxel si lo hay
y pulse **Analizar**.

| Archivo | Tamaño de píxel | Qué muestra |
|---|---|---|
| `01_cabeza_fetal_HC18.png` | `0.074836` | Circunferencia cefálica en mm (referencia: 88,81 mm) y una segunda estimación de la red de regresión |
| `02_torax_fetal.png` | — | Índice cardiotorácico («Informe completo») |
| `03_abdomen_fetal.png` | `0.1942` | Circunferencia abdominal en mm |
| `04_femur_fetal.png` | `0.1119` | Longitud del fémur en mm |
| `05_cerebro_ventriculomegalia.jpg` | — | Cribado de anomalías cerebrales |

`06_intraparto_angulo_progresion.png` va en **Partos** → abra un parto →
«Trabajo de parto» → **Partograma** → «Subir imagen y medir» (ángulo de
progresión).

### 2. Obstetricia: imágenes que NO se analizan (carpeta `10_pruebas_de_rechazo`)
En la misma pestaña **«Ecografía»**. La pantalla muestra «Imagen no
analizada», el motivo y qué hacer:

| Archivo | Motivo que muestra |
|---|---|
| `A_cabeza_pixelada.png` | Imagen borrosa o pixelada |
| `B_cabeza_borrosa.png` | Imagen borrosa o pixelada |
| `C_cabeza_diminuta_80px.png` | Resolución demasiado baja |
| `D_documento_no_es_ecografia.png` | No es una ecografía |
| `E_ovario_en_pantalla_obstetrica.jpg` | Es una ecografía ginecológica: le dice que la analice en «Masa ovárica» u «Ovario poliquístico» |
| `G_mioma_en_pantalla_obstetrica.jpg` | Es una ecografía ginecológica: le dice que la analice en «Mioma uterino» |
| `H_intraparto_en_pantalla_obstetrica.png` | Es una ecografía intraparto: le dice que la mida en Partos → Partograma |

### 3. Ginecología: imágenes que SÍ se analizan
Pestaña **«Ecografía ginecológica»**. Elija la opción y suba la imagen:

| Archivo | Opción |
|---|---|
| `07_ovario_teratoma.jpg` | Masa ovárica |
| `08_mioma_uterino.jpg` | Mioma uterino |
| `09_ovario_poliquistico.jpg` | Ovario poliquístico |

### 4. Ginecología: imágenes que NO se analizan

| Archivo | Opción elegida | Motivo que muestra |
|---|---|---|
| `F_abdomen_en_pantalla_ginecologica.png` | Mioma uterino | Es una ecografía obstétrica: le dice que vaya a la pestaña «Ecografía» |
| `I_ovario_en_opcion_mioma.jpg` | Mioma uterino | Es una ecografía de ovario: le dice que use «Masa ovárica» |
| `J_mioma_en_opcion_masa_ovarica.jpg` | Masa ovárica | Es una ecografía de útero: le dice que use «Mioma uterino» |
| `K_ovario_borroso.png` | Masa ovárica | Imagen borrosa o pixelada |
| `L_mioma_pixelado.png` | Mioma uterino | Imagen borrosa o pixelada |
| `D_documento_no_es_ecografia.png` | cualquiera | No es una ecografía |

`M_intraparto_borroso.png`, subida en el Partograma, también se rechaza por
borrosa.

---

## Qué decir del filtro (cifras medidas)

- Red EfficientNet-B0 que reconoce **6 tipos** de imagen: ecografía fetal,
  intraparto, de ovario, de útero, imagen que no es ecografía, e imagen
  ilegible.
- **99,94 %** de acierto en 6.335 imágenes de prueba que no vio al entrenar.
- Medido en esa prueba, en los 5 análisis:
  - acepta el **100 %** de las imágenes correctas;
  - rechaza entre el **98,8 % y el 100 %** de las equivocadas;
  - rechaza el **99,8 %** o más de las ilegibles y el **100 %** de las que no son ecografía.
- **Límite, dicho tal cual:** con ecografías de otros ecógrafos bajadas de
  páginas web, analizó el 87,7 %. Un 32,9 % pasó con aviso y un 12,3 % lo
  tomó por ginecológico. Útero, intraparto y ovario poliquístico vienen cada
  uno de una sola base de datos. Antes de usarlo en el hospital hay que
  validarlo con ecografías del ecógrafo propio.
- El filtro **no diagnostica**: solo decide si la imagen sirve para el
  análisis elegido.

## Origen de las imágenes

HC18 (Radboud, Zenodo), Fetal Abdominal Structures (Mendeley Data), Multicentre
Fetal Biometry (Barcelona y Londres), FOCUS (Zenodo 14597550), Fetal Brain
Abnormalities (Roboflow), IUGC MICCAI 2024 (intraparto), MMOTU (ovario),
base de miomas uterinos y Borna et al. 2025 (ovario poliquístico). Uso
académico y de demostración, según la licencia de cada base. El documento D
fue dibujado por programa.
