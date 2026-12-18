# COMPONENTES.

## Componente de pregunta.

```text

+-------------------------------------------------------+ <-- LinearLayout (vertical, padding 4dp)
|  +-------------------------------------------------+  | <-- MaterialCardView (cornerRadius 12dp)
|  |         Título Sección                          |  | <-- TextView (id: tvSectionTitle, bold,TextSize:18sp)
|  +-------------------------------------------------+  |
|  +-------------------------------------------------+  | <-- MaterialCardView (cornerRadius 12dp)
|  |         Subtítulo Sección                       |  | <-- TextView (id: tvSubSectionTitle, bold,TextSize:16sp))
|  +-------------------------------------------------+  |
|                                                       |
|  +-------------------------------------------------+  | <-- MaterialCardView (cornerRadius 12dp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical u horizontal, padding 4dp)
|  |  | Título Pregunta                           |  |  | <-- TextView (id: tvQuestionTitle, bold,TextSize:14sp)
|  |  | Subtítulo pregunta                        |  |  | <-- TextView (id: tvQuestionSubTitle,TextSize:14sp)
|  |  |                                           |  |  |
|  |  | +---------------------------------------+ |  |  | <-- LinearLayout (vertical u horizontal)
|  |  | |     Contenedor de componentes         | |  |  | 
|  |  | |    (Puede tener de 1 a N componentes) | |  |  | 
|  |  | +---------------------------------------+ |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
|                                                       |
|  +-------------------------------------------------+  | <-- MaterialCardView (cornerRadius 12dp)
|  | Informacion Sección                             |  | <-- TextView (id: tvSectionFooterTitle, bold,TextSize:14sp)
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

## Componente Subpregunta. 

### EditText (Abierta).
* El EditText debera permitir habilitar el teclado en dos tipos.
* tipo 1: numeros y decimales.
* tipo 2: numeros y texto.
<!-- 104,104A,105(Monto),106,107D*,110C1,110C2,110C3,117*(pagado),117*(donado),117*(autoconsumo),110A,119T*,119M*,119H*,119A1*,120*,
     201,202(nombres),202(paterno),202(materno),208(Años),203-A,208(meses),211C,211D,
     301A,301B,310C1,310E,311B*,311D_1*,311D_2*,311D_3*,311D_4*,311D_5*,311D_6*,311D_7*,311E*,312B*,312C_1*,312C_2*,312C_3*,312C_4*,312C_5*,312C_6*,312D,315A,315B(12,3,4,5,6,TOTAL)
     400A(3),Fecha400,416,418(2,3,4,5,10,6,7,11,8),
     505A,505B,506,512(2),513(1,2,3,4,5,6,7,8),513A1,513A2,516,517(2),518,520,536,543,545F,551,554,556Pais_Pais*,556Ext_Ext*,557*(monto),558B(Año),559-A*,559-B*,559-D*,559-F*(Total,Miembros) -->
```text
+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  Escribe tu respuesta aquí...             |  |  | <-- TextInputEditText (id: etAnswer)
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### EditText y CheckBox con Especifique.
   * El EditText superior y los checkBox siempre debera visualizarse.
   * El EditText superior se bloquerara o desbloqueara de acuerdo a 1 a más las opciones del checkbox.
   * El EditText especifique iniciara oculto pero debera aparecer si se marca una opcion y ocultarse si se desmarca.
   * Cada opción checkBox podria tener un EditText especifique debajo de cada opción.   
<!-- 524(A,B,C,D,E),530,538(A,B,C,D,E),541,558H(10,11,12) -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical u horizontal)
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Escriba Aquí                        |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  [ ] Opción 1                             |  |  | <-- MaterialCheckBox (id: cbOption1)
|  |  |  [ ] Opción 2                             |  |  | <-- MaterialCheckBox (id: cbOption2)
|  |  |      +--------------------------+         |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |      | especifique opción 2     |         |  |  | <-- TextInputEditText 
|  |  |      +--------------------------+         |  |  |
|  |  |  [ ] Opción 3                             |  |  | <-- MaterialCheckBox (id: cbOption3)
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### EditText Inactivo por RadioGroup.
* El EditText se inactivara si se marca culquier opcion.
* El EditText se activara cuando no se haya marcado ninguna opcion.
* Cuando se haya activado alguna opción del radigroup, se mantendra presionada por unos segundos la opcion y se limpiarar el radigroup.
<!-- 511B -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical u horizontal)
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  |     Inactiva por Opción 1,2,3       |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +-------------------------------------+  |  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  | (•) Opción 1                        |  |  |  | <-- MaterialRadioButton
|  |  |  | ( ) Opción 2                        |  |  |  | <-- MaterialRadioButton
|  |  |  | ( ) Opción 3                        |  |  |  | <-- MaterialRadioButton
|  |  |  +-------------------------------------+  |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### CheckBox (Cerrada-Multiple).
* El checkbox permitira seleccionar más de una opción.
* El checkbox se visualizara de 2 formas: checkbox y checkbox con especifique.
* Forma 1 : siempre aparacera el checkbox y el especifique nose visualizara nunca.
* Forma 2 : cada checkbox tendra un EditText especifique, este se mostrara bloqueado al iniciar. cuando se seleccione la opcion se habilitara el especifique de cada opcion.
* No todas las opciones del checkbox tendran su EditText especifique.
* En algunas opciones del checkbox debera aparecer al lado derecho o al terminar el titulo de la opcion un button de anexo que al presionar aparesca un dialogo informativo. 
<!-- #88,#107C*,#112,#113,114,114B,
     212,213,214,
     #300A1,301B,308C,310-C1,310E,#311A*,#314B(opción 6 con anexo),#314B1,#315,#316A,
     402(Anexo),#403,#404,#409,#415*,..
     #511,#537,#550,#558A,#558H(1,2,3,4,5,6,7,8,9),558B(No Sabe),558E1,558G  -->
```text

+------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | 
|  |  |  [x] Opción 1 (seleccionada)      [Anexo] |  |  | <-- MaterialCheckBox (id: cbOption1) | MaterialButton
|  |  |  [x] Opción 2 (seleccionada)      [Anexo] |  |  | <-- MaterialCheckBox (id: cbOption2) | MaterialButton
|  |  |      +--------------------------+         |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |      | especifique opción 2     |         |  |  | <-- TextInputEditText 
|  |  |      +--------------------------+         |  |  |
|  |  |  [x] Opción 3 (seleccionada)              |  |  | <-- MaterialCheckBox (id: cbOption3)
|  |  |      +--------------------------+         |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |      | especifique opción 3     |         |  |  | <-- TextInputEditText 
|  |  |      +--------------------------+         |  |  |
|  |  |  [ ] Opción 4 (sin marcar)                |  |  | <-- MaterialCheckBox (id: cbOption4)
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  | 
+-------------------------------------------------------+
```

### RadioGroup (Cerrada Unica).
* El RadioGroup permitira seleccionar solo una opcion.
* El RadioGroup se visualizara de 2 formas: RadioGroup y RadioGroup con especifique.
* Forma 1 : siempre aparacera el RadioGroup y el especifique nose visualizara nunca.
* Forma 2 : algunas o todas las ocpiones del RadioGroup se visulizara con EditText especifique debajo de cada opcion, este EditText se mostrara bloqueado al iniciar, cuando se seleccione la opcion se habilitara el especifique.
* No todas las opciones del checkbox tendran su EditText especifique.
* En algunas opciones del RadioGroup al presionar aparecera un dialogo donde habra preguntas que responder.
* En algunos casos (414-5,12 ó 311-7) en opciones con especifique al abrir el dialogo se agregaran datos y esos datos que se ingresaron en el dilogo se mostraran en el EditText especifique(no se podra editar). 
* Este componente tendria un botón anexo que al presionar aparecera un dialogo de información.

<!-- #102A,#103,#103A,104B_1,104B_2,#105,106A,106B,*107B(1,2,3,4),#110,110B,110C,#111(dialog con opciones),#112A,*117(1,2,3,4,5,6,7,8,9,10,11,12,13,14,17,#15,16),117(incluido),110D,#110E,121A1*,#123*(dialog con opciones)
     204,205,207,200T,210,#211A,217,
     301A,302(1,2),303,,#305,306,307,308B(5),310A,310-B1,*311(1(Anexo),2(Anexo),3(Anexo),4(Anexo),5(Anexo),6(Anexo),#7(Anexo),8,9),*312(1,2),
     #313A,314A,314D,316(1,2,3,4,5,6,7,8,12),#316(9,10,11),316B,#316C(10),317,318,319,#320
     401C,401F,401G1,401H1(7),401(Anexo),413B(1,2),413C(1,2),413D(1,2),413E(1,2),*414(1,2(anexo),3(anexo),4(anexo),#5,6(anexo),7(anexo),8(anexo),9(anexo),10,11,#12,13A(anexo),13B(anexo),14,15),#417*,*419(1,2,3,4,5,6,7,#8),419B*,420,
     501,501A,502,503,504(1,2,3,4,5,6,7,8,9,10,12,#11),#504A1,504B1,504C,506A,507,508,509,509A,#510,510A1,510B,511A1,#511A,512(1),514,515(1,2,4,5,6,7,8,9,10,#11,12),517,#517A,517B1,517C,517D(1),519,#520A,521,521A,521C,521D,523,528,535,539,542,545,545A,#545B,545C,#545D,545E,#546,547,548,548A,549,552,#555,556(1,2,3,4,5,6,7,8(evaluar en app),#9),#556_Inst*,#556_Dest*,*557(1,2,3,4,5,6,7,#8),#558C1,558D2,#558F1_A,#558F1_B,559*(1,2,3,4),559-C*,559-E*,560(1.1,1.2,1.3,1.4,1.5,1.6,1.8,#1.7,2,3,4)-->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical u horizontal)
|  |  |  +-------------------------------------+  |  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  | ( ) Opción 1                        |  |  |  | <-- MaterialRadioButton
|  |  |  | ( ) Opción 2                        |  |  |  | <-- MaterialRadioButton
|  |  |  | ( ) Opción 3                        |  |  |  | <-- MaterialRadioButton
|  |  |  |    +--------------------------+     |  |  |  | <-- TextInputLayout (OutlinedBox),bloqueado porque no esta seleccionada.
|  |  |  |    | Especifique Opción 3     |     |  |  |  | <-- TextInputEditText 
|  |  |  |    +--------------------------+     |  |  |  |
|  |  |  | (•) Opción 4                        |  |  |  | <-- MaterialRadioButton
|  |  |  |    +--------------------------+     |  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  |    | Especifique Opción 4     |     |  |  |  | <-- TextInputEditText 
|  |  |  |    +--------------------------+     |  |  |  |
|  |  |  +-------------------------------------+  |  |  |
|  |  |                  [ANEXO]                  |  |  | <-- MaterialButton
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### RadioGroup con EditText Activo/Inactivo.
* tendra  Radiogroup y un EditText.
* El Radiogroup tendra las mismas propiedades que el componente RadioGroup.
* El EditText se activara de acuerdo a las opciones que se marque en el radiogroup.
<!-- 544(1,2,3,4,5,6,7,#8),558(1,2,3(Anexo),4,5,6,#7)  -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical u horizontal)
|  |  |  +-------------------------------------+  |  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  | ( ) Opción 1                        |  |  |  | <-- MaterialRadioButton
|  |  |  | ( ) Opción 2                        |  |  |  | <-- MaterialRadioButton
|  |  |  | (•) Opción 3                        |  |  |  | <-- MaterialRadioButton
|  |  |  |    +--------------------------+     |  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  |    | Especifique Opción 3     |     |  |  |  | <-- TextInputEditText 
|  |  |  |    +--------------------------+     |  |  |  |
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Opc.3(Activa)/Opc.1,2 (Inactivo)    |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |                  [ANEXO]                  |  |  | <-- MaterialButton
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Spinner (Cerrada Unica) con EditText Especifique.
* El Spinner mostrara las opciones al presionarlo.
* El spinner se visualizara de 2 formas: Spinner y Spinner con especifique.
* Forma 1 : siempre aparacera el spinner y el especifique nose visualizara nunca.
* Forma 2 : El Spinner se visulizara con EditText especifique, este se mostrara bloqueado al iniciar, cuando se seleccione la opcion se habilitara el especifique.No todas las opciones del spinner habilitan el especifique. 
<!-- 101,113(Mayor),
     Inf200,203,203-B,209,
     Inf300,301(4),301B(Dpto)304(4),308(4),310E(Dpto),311E,319A,
     Inf400,Inf500,558B(Mes),#559B*,556Fre_Pais*,556Dpto_pais*,556Fre_Ext*,557*(frecuencia) -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- TextInputLayout (ExposedDropdownMenu)
|  |  |  --Seleccione Opción--                  ▼ |  |  | <-- AutoCompleteTextView / Spinner (id: spOptions)
|  |  +-------------------------------------------+  |  |
|  |  +-------------------------------------------+  |  | <-- TextInputLayout (OutlinedBox)
|  |  | especifique opción 3                      |  |  | <-- TextInputEditText
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Spinner y Editext activos/inactivos por checkBox.
  * El spinner tendra una lista de opciones.
  * En el EditText se ingresara números.
  * El checkbox si se activa bloqueara el spinner y el EditText, en el EditText bloqueado seteara 999999 por defecto.
  * El checkbox si se desactiva debera desbloquear el spinner y el EditText.
<!-- 529 (1,2,3,4,5), 540(1,2,3,4,5) -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical u horizontal)
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  |--Seleccione Opción--              ▼ |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Escriba aqui...                     |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  [ ] Opción 1                             |  |  | <-- MaterialCheckBox (id: cbOption1)
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```


### EditText Especifique,Spinner y Editext activos/inactivos por checkBox.
  * El EditText Especifique se ingresara texto con números.
  * El Spinner tendra una lista de opciones.
  * En el EditText se ingresara números.
  * El checkbox si se activa bloqueara el EditText Especifique,Spinner y el EditText, en el EditText bloqueado seteara 999999 por defecto.
  * El checkbox si se desactiva debera desbloquear el spinner y el EditText.
<!-- 529 (6), 540(6) -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical u horizontal)
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Especifique....                     |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  |--Seleccione Opción--              ▼ |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Escriba aqui...                     |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  [ ] Opción 1                             |  |  | <-- MaterialCheckBox (id: cbOption1)
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Agregar Registros a RecyclerView.

<!-- 118(Otros) -->
```text
+---------------------------------------------------------+ <-- LinearLayout (id: lyContainer, orientation:vertical, padding:4dp)
|                                                         |
|  Titulo                                                 | <-- TextView (id: tvTitulo, bold, textSize:18sp)
|  Subtitulo                                              | <-- TextView (id: tvSubtitulo, textSize:14sp)
|                                                         |
|  +---------------------------------------------------+  | <-- LinearLayout (id: lyContainerQuestion, orientation:vertical, padding:4dp)
|  |                                                   |  |
|  |  +---------------------------------------------+  |  |
|  |  |  +---------------------------+ +-------+    |  |  |<-- LinearLayout (id: lyContainerSelection, orientation:horizontal)
|  |  |  | Seleccione Opcion     ▼   | |Agregar|    |  |  |
|  |  |  +---------------------------+ +-------+    |  |  |
|  |  +---------------------------------------------+  |  |
|  |  +---------------------------------------------+  |  | 
|  |  | Ingrese Especifique                         |  |  | 
|  |  +---------------------------------------------+  |  |
|  |  +---------------------------------------------+  |  | <-- RecyclerView (id: rvOpciones)
|  |  |                                             |  |  |
|  |  | Opcion 1                | Editar | Eliminar |  |  |
|  |  | Opcion 2                | Editar | Eliminar |  |  | 
|  |  | Opcion 3                | Editar | Eliminar |  |  | 
|  |  |                                             |  |  |
|  |  +---------------------------------------------+  |  |
|  +---------------------------------------------------+  |
|                                                         |
+---------------------------------------------------------+
```

### Buscador Carrera/Centro.
* Al presionar el boton se visualizara un dialog que permitira seleccionar el centro de estudios o carrera profesional. 
* El dialog de centro de estudios un editText buscador y una RecyclerView que muestra los centros de acuerdo al editText buscador.
* El dialog de carrera un editText buscador y una RecyclerView que muestra los centros de acuerdo al editText buscador.
<!-- 301A,301B,310C1,310E -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- TextInputLayout (OutlinedBox)
|  |  |         Escriba nombre de .....           |  |  | <-- TextInputEditText 
|  |  +-------------------------------------------+  |  |
|  |                codigo: 411016                   |  | <-- TextView (id: tvTitleCode,TextSize:14sp)/TextView (id: tvCode,TextSize:14sp)
|  |             +------------------+                |  | <-- MaterialButton
|  |             |      Buscar      |                |  | 
|  |             +------------------+                |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Buscador de lugar.
* Al presionar el boton se visualizara un dialog que permitira seleccionar el lugar.
* Dentro del dialogo debera haber 2 opciones: distrito y pais.
* en la opcion distrito debera aparecer: ubigeo(TextView),departamento(Spinner),provincia(spinner),distrito(Spinner).
* en la opcion pais debera aparecer: ubigeo(TextView),continente(Spinner),pais(Spinner).
* los datos de los spinner seran cargados desde una tabla en la base de datos.
* los spinner deberan tener caidas ose asi selecciono departamento de lima deberan aparecer provincias de lima, si selecciono la provincia de lima deberan aparecer solo distritos de la provincia que seleccione. 
<!-- 308C(buscador),401G,401G2,420(buscador),558D2(Buscador) -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |                Ubigeo: 411016                   |  | <-- TextView (id: tvTitleCode,TextSize:14sp)/TextView (id: tvCode,TextSize:14sp)
|  |                Lugar: Lima,Lima,Lince           |  | <-- TextView (id: tvTitleCode,TextSize:14sp)/TextView (id: tvCode,TextSize:14sp)
|  |             +------------------+                |  | <-- MaterialButton
|  |             |      Buscar      |                |  | 
|  |             +------------------+                |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Button Items .
* Al presionar el boton se visualizara un dialog.
* El dialog tendra un boton(Agregar), un editText y un recyclerview con 2 columnas (codigo,descripción)
* se escribira en el editText luego se preisonara el boton ingresar y se agregara el texto en el recyclerview, el codigo sera incremental.
* Cada registro del recyclerview de podra editar o eliminar.
<!-- 401 -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|               +------------------+                    | <-- MaterialButton
|               |      Items       |                    |   
|               +------------------+                    |  
+-------------------------------------------------------+
```

### Button Observación .
* Al presionar el boton se visualizara un dialog de captura de observación.
* El dialog tendra un título en la parte superior, un Edittext para ingresar texto ,un botón cerrar y boton Guardar.
<!-- 110,111,558D2(Obs) -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|               +------------------+                    | <-- MaterialButton
|               |   Observacion    |                    |   
|               +------------------+                    |  
+-------------------------------------------------------+
```

### Especificaciones de componentes :
* **Componente de pregunta :** Este debe aparecer siempre para cada pregunta.
* El Título Sección se visualiza si la pregunta es la primera de la seccion, no siempre se visualiza.
* El Subtítulo Sección se visualiza en alguna parte de la sección,no siempre se visualiza.
* La Información Sección se visualiza en alguna parte de la seccion,no siempre se visualiza.
* El contenedor de componentes podra tener uno o varios componentes (EditText,Spinner,RadioGroup,CheckBox) del mismo tipo o diferentes.
* **Componente de Subpregunta:** Este componente se inserta en el contenedor de componentes del componente de pregunta.este componente se visualiza en 2 casos.
* Caso 1: la pregunta no contiene subpreguntas, solo aparecera en el contenedor de componentes solo 1 componente subpregunta (EditText,Spinner,RadioGroup,CheckBox).
* Caso 2: la pregunta contiene subpreguntas, aparecera en el contenedor de componentes de 1 a más componentes subpregunta (EditText,Spinner,RadioGroup,CheckBox).
* Los TextView de tvQuestionSubTitle,tvSubQuestionSubTitle y tvSectionFooterTitle no siempre se visualizan. 
* El componente subpregunta Radigroup en algunos casos cuando se seleccione una opción debera mostrar un dialogo con preguntas y subpreguntas.
* En los dialogos tienen una vista parecida a una seccion , ya que peude contener preguntas,subpreguntas, saltos.
* El componente subpregunta Spinner en ocasiones tiene una opción que al seleccionar debe mostrar un editText debajo del spinner que se selecciono,pero al deseleccionar debe desaparecer.
* El componente subpregunta Radigroup en ocasiones tiene una opción que al marcar debe mostrar un editText debajo de la opcion que se marco,pero al desmarcarse debe desaparecer.
* El componente subpregunta CheckBox  en ocasiones tiene una opción  que al marcar debe inhabilitar las otras opciones diferentes a la que se marco.
* El componente subpregunta CheckBox en ocasiones tiene una opción que al marcar debe mostrar un editText debajo de la opcion que se marco,pero al desmarcarse debe desaparecer.
* En los componenetes de subpregunta Radiogroup y CheckBox el orden de las opciones no es secuencial sino que puede ser arbitrario.ya que la opcion 1 puede estar en orden 3 (opcion 2, opcion 3,opcion 1)
* los componentes deberan ser mantenibles o escalables ya que pueden cambiar en el tiempo.peude agregarse nuevos componentes entre componentes ya establecidos, se puede eliminar,agregar o cambiar el orden de los opciones, cambiar equitiquetas, ocultar componentes.

* Cambiar el orden de views dentro del componente.
* intercatuar entre componentes de una pregunta, ya que un check puede ocultar otro componente.
* quitar propiedades de cardview para que nos evea dos pregunta en una.
* FALTA ANALIZAR EL COMPONENTE PARA 559-4  
* pregunta 558-7 tiene que volver a evaluarse ya que en pdf presenta opcion 7 pero en tablet 7A que al dar si aparece otras subpreguntas.
*  analisar 111,123 para fijar compponenete dialogo que retorno valor seleccionado.
*  analizar modulo de mascotas para fijar componente.
* analizar modulo 200 doble


### Ejemplo de como debe visualizarse preguntas y subpreguntas en una sección :
* Se visualiza las sección Actividades con 2 preguntas 501A y 502.
* En el inicio de seccion se visualiza tvSectionTitle y tvSubSectionTitle de la pregunta 501A.
* En la pregunta 502 no se visualiza tvSectionTitle y tvSubSectionTitle pero si se visualiza tvSectionFooterTitle.
* tvSectionTitle,tvSubSectionTitle y tvSectionFooterTitle tienen visulizacion variable, es algo que debo manejar con un estado o condicion. ya que hay ocasiosiones debe poner titulos al inicio , final o entre de preguntas de la seccion. 
* La pregunta 501A tiene 1 subpreguntas pero que se ve como una pregunta en si misma.
* La pregunta 502 tiene 2 subpreguntas que se visulizan como tal ya que tiene 502_1 y 502_2.
* una sección contiene un grupo de preguntas.
```text

+-------------------------------------------------------+ <-- LinearLayout (id: lyContainer,vertical, padding 4dp)
|  +-------------------------------------------------+  | <-- MaterialCardView (id: cardViewSection,cornerRadius 12dp,visibility:visible)
|  |                   ACTIVIDADES                   |  | <-- TextView (id: tvSectionTitle, bold,TextSize:18sp)
|  +-------------------------------------------------+  |
|  +-------------------------------------------------+  | <-- MaterialCardView (id: cardViewSubSection,cornerRadius 12dp,visibility:visible)
|  |                Actividad Primaria               |  | <-- TextView (id: tvSubSectionTitle, bold,TextSize:16sp)
|  +-------------------------------------------------+  |
|                                                       |
|  +-------------------------------------------------+  | <-- MaterialCardView (id: cardViewQuestions,cornerRadius 12dp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (id: lyContainerQuestion,vertical, padding 4dp)
|  |  | 501A. Cuanto gana Mensualmente en la      |  |  | <-- TextView (id: tvQuestionTitle, bold,TextSize:14sp)
|  |  | actividad primaria que realiza?           |  |  | 
|  |  | (Diga el monto en soles)                  |  |  | <-- TextView (id: tvQuestionSubTitle,TextSize:14sp))
|  |  |                                           |  |  |
|  |  | +---------------------------------------+ |  |  | <-- LinearLayout (id: lyContainerSubQuestions,vertical)
|  |  | |                                       | |  |  | 
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (vertical)
|  |  | | | | Ingrese Monto                 | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) 
|  |  | | | | S/.                           | | | |  |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp) 
|  |  | | | | +---------------------------+ | | | |  |  | <-- TextInputLayout (OutlinedBox)
|  |  | | | | | Escriba Aquí              | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | | +---------------------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  | 
|  |  | |                                       | |  |  |             
|  |  | +---------------------------------------+ |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
|                                                       | <-- MaterialCardView (cornerRadius 12dp,visibility:gone)
+-------------------------------------------------------+

+-------------------------------------------------------+ <-- LinearLayout (id: lyContainer,vertical, padding 4dp)
|                                                       | <-- MaterialCardView (id: cardViewSection,cornerRadius 12dp,visibility:gone)
|                                                       | <-- MaterialCardView (id: cardViewSubSection,cornerRadius 12dp,visibility:gone)
|  +-------------------------------------------------+  | <-- MaterialCardView (id: cardViewQuestions,cornerRadius 12dp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (id: lyContainerQuestion,vertical, padding 4dp)
|  |  | 501                                       |  |  | <-- TextView (id: tvQuestionTitle, bold,TextSize:14sp)
|  |  |                                           |  |  | <-- TextView (id: tvQuestionSubTitle,TextSize:14sp,visibility:gone)
|  |  | +---------------------------------------+ |  |  | <-- LinearLayout (id: lyContainerSubQuestions,vertical)
|  |  | |                                       | |  |  | 
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (vertical)
|  |  | | | | a) ¿CUÁL ES LA OCUPACIÓN 1?   | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) 
|  |  | | | |                               | | | |  |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) 
|  |  | | | | +---------------------------+ | | | |  |  | <-- TextInputLayout (OutlinedBox)
|  |  | | | | | Escriba Aquí              | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | | +---------------------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  | 
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (vertical)
|  |  | | | | b) ¿CUÁL ES LA OCUPACIÓN 2?   | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) 
|  |  | | | |                               | | | |  |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) 
|  |  | | | | +---------------------------+ | | | |  |  | <-- TextInputLayout (OutlinedBox)
|  |  | | | | | Escriba Aquí              | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | | +---------------------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  |
|  |  | |                                       | |  |  |             
|  |  | +---------------------------------------+ |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
|                                                       | <-- MaterialCardView (cornerRadius 12dp,visibility:gone)
+-------------------------------------------------------+

+-------------------------------------------------------+ <-- LinearLayout (id: lyContainer,vertical, padding 4dp)
|                                                       | <-- MaterialCardView (id: cardViewSection,cornerRadius 12dp,visibility:gone)
|                                                       | <-- MaterialCardView (id: cardViewSubSection,cornerRadius 12dp,visibility:gone)
|  +-------------------------------------------------+  | <-- MaterialCardView (id: cardViewQuestions,cornerRadius 12dp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (id: lyContainerQuestion,vertical, padding 4dp)
|  |  | 501B.¿CUÁNTO TIEMPO TRABAJA UD.           |  |  | <-- TextView (id: tvQuestionTitle, bold,TextSize:14sp)
|  |  |                                           |  |  | <-- TextView (id: tvQuestionSubTitle,TextSize:14sp,visibility:gone)
|  |  | +---------------------------------------+ |  |  | <-- LinearLayout (id: lyContainerSubQuestions,vertical)
|  |  | |                                       | |  |  | 
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (Horizontal) 
|  |  | | | |       +---------------------+ | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) /TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) /TextInputLayout (OutlinedBox)
|  |  | | | | Años: | Escriba Aquí        | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | |       +---------------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  | 
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (Horizontal) 
|  |  | | | |       +---------------------+ | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) /TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) /TextInputLayout (OutlinedBox)
|  |  | | | | Meses:| Escriba Aquí        | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | |       +---------------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  |
|  |  | |                                       | |  |  |             
|  |  | +---------------------------------------+ |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
|                                                       | <-- MaterialCardView (cornerRadius 12dp,visibility:gone)
+-------------------------------------------------------+

+-------------------------------------------------------+ <-- LinearLayout (id: lyContainer,vertical, padding 4dp)
|                                                       | <-- MaterialCardView (id: cardViewSection,cornerRadius 12dp,visibility:gone)
|                                                       | <-- MaterialCardView (id: cardViewSubSection,cornerRadius 12dp,visibility:gone)
|  +-------------------------------------------------+  | <-- MaterialCardView (id: cardViewQuestions,cornerRadius 12dp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (id: lyContainerQuestion,vertical, padding 4dp)
|  |  | 501C.¿CUÁNTAS HORAS TRABAJO EN LA SEMANA  |  |  | <-- TextView (id: tvQuestionTitle, bold,TextSize:14sp)
|  |  |                                           |  |  | <-- TextView (id: tvQuestionSubTitle,TextSize:14sp,visibility:gone)
|  |  | +---------------------------------------+ |  |  | <-- LinearLayout (id: lyContainerSubQuestions,vertical)
|  |  | |                                       | |  |  | 
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (Horizontal) 
|  |  | | | |           +-----------------+ | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) /TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) /TextInputLayout (OutlinedBox)
|  |  | | | | Domingo:  | Escriba Aquí    | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | |           +-----------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  | 
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (Horizontal) 
|  |  | | | |           +-----------------+ | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) /TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) /TextInputLayout (OutlinedBox)
|  |  | | | | Lunes:    | Escriba Aquí    | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | |           +-----------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  |
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (Horizontal) 
|  |  | | | |           +-----------------+ | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) /TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) /TextInputLayout (OutlinedBox)
|  |  | | | | Martes   :| Escriba Aquí    | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | |           +-----------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  |
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (Horizontal) 
|  |  | | | |           +-----------------+ | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) /TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) /TextInputLayout (OutlinedBox)
|  |  | | | | Miercoles:| Escriba Aquí    | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | |           +-----------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  |
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (Horizontal) 
|  |  | | | |           +-----------------+ | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) /TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) /TextInputLayout (OutlinedBox)
|  |  | | | | Jueves   :| Escriba Aquí    | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | |           +-----------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  |
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (Horizontal) 
|  |  | | | |           +-----------------+ | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) /TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) /TextInputLayout (OutlinedBox)
|  |  | | | | Viernes  :| Escriba Aquí    | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | |           +-----------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  |
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (Horizontal) 
|  |  | | | |           +-----------------+ | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) /TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) /TextInputLayout (OutlinedBox)
|  |  | | | | Sabado   :| Escriba Aquí    | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | |           +-----------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  |
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (Horizontal) 
|  |  | | | |                               | | | |  |  | 
|  |  | | | | Total    :      0             | | | |  |  | <-- TextView (bold,TextSize:14sp) /TextView (bold,TextSize:14sp)
|  |  | | | |                               | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  |
|  |  | |                                       | |  |  |             
|  |  | +---------------------------------------+ |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
|                                                       | <-- MaterialCardView (cornerRadius 12dp,visibility:gone)
+-------------------------------------------------------+

+-------------------------------------------------------+ <-- LinearLayout (id: lyContainer,vertical, padding 4dp)
|                                                       | <-- MaterialCardView (id: cardViewSection,cornerRadius 12dp,visibility:gone)
|                                                       | <-- MaterialCardView (id: cardViewSubSection,cornerRadius 12dp,visibility:gone)
|  +-------------------------------------------------+  | <-- MaterialCardView (id: cardViewQuestions,cornerRadius 12dp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (id: lyContainerQuestion,vertical, padding 4dp)
|  |  | 501D. ¿Cuanto fue el ingreso total en el  |  |  | <-- TextView (id: tvQuestionTitle, bold,TextSize:14sp)
|  |  |       mes anterior por los siguientes     |  |  |
|  |  |       conceptos.                          |  |  |
|  |  |                                           |  |  | <-- TextView (id: tvQuestionSubTitle,TextSize:14sp,visibility:gone)
|  |  | +---------------------------------------+ |  |  | <-- LinearLayout (id: lyContainerSubQuestions,vertical)
|  |  | |                                       | |  |  | 
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (vertical)
|  |  | | | | A. Ingreso Total              | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) 
|  |  | | | |                               | | | |  |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) 
|  |  | | | | +---------------------------+ | | | |  |  | <-- TextInputLayout (OutlinedBox)
|  |  | | | | | Escriba Aquí              | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | | +---------------------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  | 
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (id: cardViewSubQuestions,cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (vertical)
|  |  | | | | b) ¿CUÁL ES LA OCUPACIÓN 2?   | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) 
|  |  | | | |                               | | | |  |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp,visibility:gone) 
|  |  | | | | +---------------------------+ | | | |  |  | <-- TextInputLayout (OutlinedBox)
|  |  | | | | | Escriba Aquí              | | | | |  |  | <-- TextInputEditText (id: etAnswer)
|  |  | | | | +---------------------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  |
|  |  | |                                       | |  |  |             
|  |  | +---------------------------------------+ |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
|                                                       | <-- MaterialCardView (cornerRadius 12dp,visibility:gone)
+-------------------------------------------------------+

+-------------------------------------------------------+ <-- LinearLayout (vertical, padding 4dp)
|                                                       |
|  +-------------------------------------------------+  | <-- MaterialCardView (cornerRadius 12dp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical, padding 4dp)
|  |  | 502. ¿Cuanto recibio por concepto de ...  |  |  | <-- TextView (id: tvQuestionTitle, bold,TextSize:14sp)
|  |  | No visible en esta ocasion                |  |  | <-- TextView (id: tvQuestionSubTitle,TextSize:14sp))
|  |  |                                           |  |  |
|  |  | +---------------------------------------+ |  |  | <-- LinearLayout (vertical)
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (vertical u horizontal)
|  |  | | | | 502_1. pensión de separación? | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) 
|  |  | | | | No visible                    | | | |  |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp) 
|  |  | | | | +---------------------------+ | | | |  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  | | | | | (•) Si                    | | | | |  |  | <-- MaterialRadioButton
|  |  | | | | | ( ) No                    | | | | |  |  | <-- MaterialRadioButton
|  |  | | | | +---------------------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  |    
|  |  | |                                       | |  |  | 
|  |  | | +-----------------------------------+ | |  |  | <-- MaterialCardView (cornerRadius 12dp)
|  |  | | | +-------------------------------+ | | |  |  | <-- LinearLayout (vertical u horizontal)
|  |  | | | | 502_2. pensión de alimentos?  | | | |  |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp) 
|  |  | | | | No visible                    | | | |  |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp) 
|  |  | | | | +---------------------------+ | | | |  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  | | | | | (•) Si                    | | | | |  |  | <-- MaterialRadioButton
|  |  | | | | | ( ) No                    | | | | |  |  | <-- MaterialRadioButton
|  |  | | | | +---------------------------+ | | | |  |  |
|  |  | | | +-------------------------------| | | |  |  |
|  |  | | +-----------------------------------+ | |  |  | 
|  |  | +---------------------------------------+ |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
|                                                       |
|  +-------------------------------------------------+  | <-- MaterialCardView (cornerRadius 12dp)
|  | La actividad primaria es el ingreso mensual     |  | <-- TextView (id: tvSectionFooterTitle, bold,TextSize:14sp)        
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

| ID | Código | Código padre | Tipo de elemento | Nivel | Texto | Subtexto | Tipo respuesta | Componente | Orden | Orientación | Visible |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Q-501A | 501A | — | Pregunta | Pregunta | ¿Cuánto gana mensualmente en la actividad primaria que realiza? | Diga el monto en soles | Abierta numérica | 1 | Vertical | Sí |
| C-501A-01 | 501A-01 | 501A | Componente | Componente | Ingrese Monto | S/. | Numérico decimal | 1 | Vertical | Sí |
| Q-502 | 502 | — | Pregunta | Pregunta | ¿Cuánto recibió por concepto de...? | — | Pregunta compuesta | 2 | Vertical | Sí |
| Q-502-1 | 502_1 | 502 | Subpregunta | Subpregunta | Pensión de separación? | — | Cerrada única | 1 | Vertical | Sí |
| C-502-1-01 | 502_1-01 | 502_1 | Componente | Componente | — | — | RadioGroup | 1 | Vertical | Sí |
| Q-502-2 | 502_2 | 502 | Subpregunta | Subpregunta | Pensión de alimentos? | — | Cerrada única | 2 | Vertical | Sí |
| C-502-2-01 | 502_2-01 | 502_2 | Componente | Componente | — | — | RadioGroup | 1 | Vertical | Sí |


```text
+---------------------------------------------------------+ <-- LinearLayout (id: lyContainer, orientation:vertical, padding:4dp)
|                                                         |
|  Titulo                                                 | <-- TextView (id: tvTitulo, bold, textSize:18sp)
|  Subtitulo                                              | <-- TextView (id: tvSubtitulo, textSize:14sp)
|                                                         |
|  +---------------------------------------------------+  | <-- LinearLayout (id: lyContainerQuestion, orientation:vertical, padding:4dp)
|  |                                                   |  |
|  |  +---------------------------------------------+  |  |
|  |  |  +---------------------------+ +-------+    |  |  |<-- LinearLayout (id: lyContainerSelection, orientation:horizontal)
|  |  |  | Seleccione Opcion     ▼   | |Agregar|    |  |  |
|  |  |  +---------------------------+ +-------+    |  |  |
|  |  +---------------------------------------------+  |  |
|  |  +---------------------------------------------+  |  | 
|  |  | Ingrese Especifique                         |  |  | 
|  |  +---------------------------------------------+  |  |
|  |  +---------------------------------------------+  |  | <-- RecyclerView (id: rvOpciones)
|  |  |                                             |  |  |
|  |  | Opcion 1                | Editar | Eliminar |  |  |
|  |  | Opcion 2                | Editar | Eliminar |  |  | 
|  |  | Opcion 3                | Editar | Eliminar |  |  | 
|  |  |                                             |  |  |
|  |  +---------------------------------------------+  |  |
|  +---------------------------------------------------+  |
|                                                         |
+---------------------------------------------------------+
```

### DIALOG CARRERA
- Al presionar el botón se visualizará un Dialog de captura de observación.  
- El Dialog tendrá un título en la parte superior (`TextView`), un campo para ingresar texto (`EditText`), un botón Cerrar (`Button`) y un botón Guardar (`Button`).
- El `EditText` deberá permitir configurar dos tipos de teclado:
- **Tipo 1:** Numérico con soporte para decimales.
- **Tipo 2:** Alfanumérico (números y texto).
<!-- 301A -->
```text
+---------------------------------------------------------+ <-- LinearLayout 
|                                                         |
|           Ingrese el Nombre de la Carrera               | <-- textView
|                                                         |
|  +---------------------------------------------------+  |
|  |            Titulo/opcion                          |  | <-- textView
|  +---------------------------------------------------+  |
|  +---------------------------------------------------+  |
|  |           Ingrese Busqueda.....                   |  | <-- EditText
|  +---------------------------------------------------+  |
|  +---------------------------------------------------+  | <-- RecycleView 
|  |     Carrera Superior Unv.     |     Codigo        |  | <-- CardView(header)
|  +---------------------------------------------------+  |
|  |     Opcion 1                  |      231345       |  | <-- Adapter(item)
|  |     Opcion 2                  |                   |  | 
|  |     Opcion 3                  |                   |  |
|  |     Opcion 1                  |                   |  |
|  |     Opcion 1                  |                   |  |
|  +---------------------------------------------------+  |
|         +---------+             +---------+             |
|         | Aceptar |             |Cancelar |             | <-- Button/Button 
|         +---------+             +---------+             |
+---------------------------------------------------------+

```

### Dialog  Centro de Estudios 
- Al presionar el botón correspondiente se visualizará un Dialog para seleccionar el Centro de Estudios. 
- El Dialog tendrá un título principal en la parte superior (`TextView`).
- Se mostrarán dos títulos u opciones informativas (`TextView`).
- Contará con un campo de búsqueda (`EditText`) para filtrar los centros de estudios.
- Se visualizará un `RecyclerView` con una lista de centros de estudios, mostrando las columnas: Carrera Superior Universitaria, Localidad y Código.
- Cada registro de la lista se generará mediante un Adapter (`CardView`).
- En la parte inferior tendrá dos botones: Aceptar (`Button`) y Cancelar (`Button`).
- Al seleccionar un registro y presionar Aceptar, se confirmará la selección. El botón Cancelar cerrará el Dialog sin aplicar cambios.
- <!--301B -->
```text

+---------------------------------------------------------+ <-- LinearLayout 
|                                                         |
|       Ingrese el Nombre del Centro de Estudios          | <-- textView
|                                                         |
|  +---------------------------------------------------+  |
|  |            Titulo/opcion 1                        |  | <-- textView
|  +---------------------------------------------------+  |
|  +---------------------------------------------------+  |
|  |            Titulo/opcion 2                        |  | <-- textView
|  +---------------------------------------------------+  |
|  +---------------------------------------------------+  |
|  |           Ingrese Busqueda.....                   |  | <-- EditText
|  +---------------------------------------------------+  |
|  +---------------------------------------------------+  | <-- RecycleView 
|  | Carrera Superior Unv. |    Localidad    | Codigo  |  | <-- CardView(header)
|  +---------------------------------------------------+  |
|  |     Opcion 1          |      231345     |         |  | <-- Adapter(item)
|  |     Opcion 2          |                 |         |  | 
|  |     Opcion 3          |                 |         |  |
|  |     Opcion 1          |                 |         |  |
|  |     Opcion 1          |                 |         |  |
|  +---------------------------------------------------+  |
|         +---------+             +---------+             |
|         | Aceptar |             |Cancelar |             | <-- Button/Button 
|         +---------+             +---------+             |
+---------------------------------------------------------+
```

### Dialog Carrera Técnica .
- Al presionar el botón correspondiente se visualizará un Dialog para seleccionar la Carrera Técnica.
- El Dialog tendrá un título en la parte superior (`TextView`) indicando el nombre de la carrera.
- Se incluirá un `RadioGroup` para seleccionar entre dos opciones mediante `MaterialRadioButton`, con orientación horizontal o vertical.
- Contará con un campo de búsqueda (`EditText`) para filtrar las carreras disponibles.
- Se visualizará un `RecyclerView` con el listado de carreras, mostrando las columnas: Carrera Superior Universitaria y Código.
- Cada registro se generará dinámicamente mediante un Adapter (`CardView`).
- En la parte inferior tendrá dos botones: Aceptar (`Button`) y Cancelar (`Button`).
- Al seleccionar una carrera y presionar Aceptar, se confirmará la selección. El botón Cancelar cerrará el Dialog sin aplicar cambios.
- <!--310C1 -->
```text
+---------------------------------------------------------+ <-- LinearLayout 
|                                                         |
|           Ingrese el Nombre de la Carrera Tecnica       | <-- textView
|                                                         |
|  +---------------------------------------------------+  | <-- RadioGroup(orientation:vertical u horizontal)
|  |           Opcion 1(•)  Opcion 2(•)                |  | <-- MaterialRadioButton
|  +---------------------------------------------------+  |
|  +---------------------------------------------------+  |
|  |           Ingrese Busqueda.....                   |  | <-- EditText
|  +---------------------------------------------------+  |
|  +---------------------------------------------------+  | <-- RecycleView 
|  |     Carrera Superior Unv.     |     Codigo        |  | <-- CardView(header)
|  +---------------------------------------------------+  |
|  |     Opcion 1                  |      231345       |  | <-- Adapter(item)
|  |     Opcion 2                  |                   |  | 
|  |     Opcion 3                  |                   |  |
|  |     Opcion 1                  |                   |  |
|  |     Opcion 1                  |                   |  |
|  +---------------------------------------------------+  |
|         +---------+             +---------+             |
|         | Aceptar |             |Cancelar |             | <-- Button/Button 
|         +---------+             +---------+             |
+---------------------------------------------------------+
```

### Dialog de búsqueda y selección de CETPRO .
- Al presionar el botón correspondiente se visualizará un Dialog para buscar y seleccionar un CETPRO.
- El Dialog tendrá un título en la parte superior (`TextView`) indicando el nombre del CETPRO.
- Contará con un campo de ingreso de texto (`TextInputLayout` y `TextInputEditText`) para escribir el nombre del CETPRO que se desea buscar.
- Tendrá un botón Buscar (`Button`) para ejecutar la búsqueda según el texto ingresado.
- Se visualizará un `RecyclerView` con los resultados de búsqueda, mostrando las columnas: Carrera Superior Universitaria y Código.
- Cada registro se generará dinámicamente mediante un Adapter (`CardView`).
- En la parte inferior tendrá dos botones: Aceptar (`Button`) y Cancelar (`Button`).
- Al seleccionar un registro y presionar Aceptar, se confirmará la selección del CETPRO. El botón Cancelar cerrará el Dialog sin aplicar cambios.
- <!--310E -->
```text
+---------------------------------------------------------------+ <-- LinearLayout 
|                                                               |
|               Ingrerse el nombre del CETPRO                   | <-- textView
|   + -------------------------------------------------------+  |
|   | +----------------------------------------------------+ |  | <-- TextInputLayout (OutlinedBox)
|   | |           Escribe tu respuesta aquí...             | |  | <-- TextInputEditText
|   | +----------------------------------------------------+ |  |
|   |                  +--------------+                      |  |
|   |                  |  Buscar      |                      |  |  <-- Button
|   |                  +--------------+                      |  |
|    +-------------------------------------------------------+  |
|                                                               |
|    +---------------------------------------------------+      | <-- RecycleView 
|    |     Carrera Superior Unv.     |     Codigo        |      | <-- CardView(header)
|    +---------------------------------------------------+      |
|    |     Opcion 1                  |      231345       |      | <-- Adapter(item)
|    |     Opcion 2                  |                   |      | 
|    |     Opcion 3                  |                   |      |
|    |     Opcion 1                  |                   |      |
|    |     Opcion 1                  |                   |      |
|    +---------------------------------------------------+      |
|         +---------+             +---------+                   |
|         | Aceptar |             |Cancelar |                   | <-- Button/Button 
|         +---------+             +---------+                   |
+---------------------------------------------------------------+

```

```text
+---------------------------------------------------------------+ <-- LinearLayout 
|   Titulo                                                      | <-- textView
|   Subtitulo                                                   | <-- textView
|   + -------------------------------------------------------+  |
|   | +-------------------------------+   +----------------+ |  | 
|   | |           Escriba             |   |      Agrega    | |  | <-- EditText/Button
|   | +-------------------------------+   +----------------+ |  |
|   + -------------------------------------------------------|  |
|   +--------------------------------------------------------+  | <-- RecycleView 
|   |                   Telefono                             |  | <-- CardView(header)
|   +--------------------------------------------------------+  |
|   |                                                        |  | <-- Adapter(item)
|   |                                                        |  | 
|   |                                                        |  |
|   |                                                        |  |
|   |                                                        |  |
|   +--------------------------------------------------------+  |
+---------------------------------------------------------------+

```

