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
<!-- 400A(3),Fecha400,416,418(2,3,4,5,10,6,7,11,8),419B*
     505A,505B,506,512(2),513(1,2,3,4,5,6,7,8),513A1,513A2,516,517(2),518,520,536,543,545F,551,554,559A*,559B*,559D*,559F1*(Total),559F2*(Miembros),560A*,560D*,560F1*(Total),560F1*(Mienbros) -->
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
### EditText Activo/Inactivo por CheckBox.
<!-- 524(A,B,C,D,E),530,538(A,B,C,D,E),541,558B(Año) -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical u horizontal)
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Escriba Aquí                        |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  [ ] Opción                               |  |  | <-- MaterialCheckBox (id: cbOption)
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### EditText con CheckBox.
<!-- 558H(10,11,12) -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical u horizontal)
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Escriba Aquí                        |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  [ ] Opción 1                          |  |  | <-- MaterialCheckBox (id: cbOption1)
|  |  |  [ ] Opción 2                          |  |  | <-- MaterialCheckBox (id: cbOption2)
|  |  |  [ ] Opción 3                          |  |  | <-- MaterialCheckBox (id: cbOption3)
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```
### EditText Inactivo por RadioGroup.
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

### EditText Inicial Activo/Inactivo por RadioGroup.
<!-- -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical u horizontal)
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Opc.1(Activa)/Opc.2 (Inactivo)      |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +-------------------------------------+  |  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  | (•) Opción 1                        |  |  |  | <-- MaterialRadioButton
|  |  |  | ( ) Opción 2                        |  |  |  | <-- MaterialRadioButton
|  |  |  +-------------------------------------+  |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### EditText Final Activo/Inactivo por RadioGroup.
<!-- 414*(5,12),419*(8),504(11),515(11),544(1,2,3,4,5,6,7),556*(8,9),558(1,2,3,4,5,6),560*(1.7)   -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical u horizontal)
|  |  |  +-------------------------------------+  |  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  | (•) Opción 1                        |  |  |  | <-- MaterialRadioButton
|  |  |  | ( ) Opción 2                        |  |  |  | <-- MaterialRadioButton
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Opc.1(Activa)/Opc.2 (Inactivo)      |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### EditText Especifique y valor Activo/Inactivo por RadioGroup.
<!--544(8),558(7)  -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- LinearLayout (vertical u horizontal)
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Opc.1(Activa)/Opc.2 (Inactivo)      |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +-------------------------------------+  |  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  | (•) Opción 1                        |  |  |  | <-- MaterialRadioButton
|  |  |  | ( ) Opción 2                        |  |  |  | <-- MaterialRadioButton
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Opc.1(Activa)/Opc.2 (Inactivo)      |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### CheckBox (Cerrada-Multiple).
<!--558B(1),558E1,558G  -->
```text

+------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | 
|  |  |  [x] Opción 1 (seleccionada)              |  |  | <-- MaterialCheckBox (id: cbOption1)
|  |  |  [ ] Opción 2 (sin marcar)                |  |  | <-- MaterialCheckBox (id: cbOption2)
|  |  |  [ ] Opción 3 (sin marcar)                |  |  | <-- MaterialCheckBox (id: cbOption3)
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### CheckBox activado con especifique posterior.
<!-- P300A1,314B,314B1,316A,403,404,409,415*,511,537,550,558H(1,2,3,4,5,6,7,8,9) -->
```text

+------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | 
|  |  |  [ ] Opción 1 (sin marcar)                |  |  | <-- MaterialCheckBox (id: cbOption1)
|  |  |  [x] Opción 2 (seleccionada)              |  |  | <-- MaterialCheckBox (id: cbOption2)
|  |  |      +--------------------------+         |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |      | especifique opción 2     |         |  |  | <-- TextInputEditText 
|  |  |      +--------------------------+         |  |  |
|  |  |  [x] Opción 3 (seleccionada)              |  |  | <-- MaterialCheckBox (id: cbOption3)
|  |  |      +--------------------------+         |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |      | especifique opción 3     |         |  |  | <-- TextInputEditText 
|  |  |      +--------------------------+         |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### CheckBox con anexo por opcion
<!-- 402 -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | 
|  |  |                     +------------+        |  |  | <-- MaterialCheckBox/TextInputLayout (OutlinedBox)
|  |  |  [ ] Opción 1       |   Anexo1   |        |  |  | <-- TextInputEditText 
|  |  |                     +------------+        |  |  |
|  |  |                     +------------+        |  |  | <-- MaterialCheckBox/TextInputLayout (OutlinedBox)
|  |  |  [x] Opción 2       |   Anexo2   |        |  |  | <-- TextInputEditText 
|  |  |                     +------------+        |  |  |
|  |  |                     +------------+        |  |  | <-- MaterialCheckBox/TextInputLayout (OutlinedBox)
|  |  |  [ ] Opción 3       |   Anexo3   |        |  |  | <-- TextInputEditText 
|  |  |                     +------------+        |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### RadioGroup (Cerrada Unica).
<!-- 303,306,307,308B(5),310-B1,312(2),314A,314D,316(9),316B,316C(8),
     401C,401F,401G,401H1(7),401,413B(1,2),413C(1,2),413D(1,2),413E(1,2),414(1,10,11,14,15),419(1,2,3,4,5,6,7),419B(1,2,3,4,5,6,7,8),
     501A,502,503,504(1,2,3,4,5,6,7,8,9,10,12),504B1,504C,506A,507,508,509,509A,510A1,510B,511A1,512(1),514,515(1,2,4,5,6,7,8,9,10,12),517,517B1,517C,517D(1),519,520A,521,521A,521C,523,528,535,539,542,545,547,548,548A,549,552,556*(1,2,3,4,5,6,7,8),558D2,559*(1,2,3),559(4),559C*,559E*,560*(1.1,1.2,1.3,1.4,1.5,1.6,1.8,2,3,4),560C*,560E*-->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  (•) Opción 1                             |  |  | <-- MaterialRadioButton
|  |  |  ( ) Opción 2                             |  |  | <-- MaterialRadioButton
|  |  |  ( ) Opción 3                             |  |  | <-- MaterialRadioButton
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### RadioGroup con Especifique.(UNA OPCION PueDE ABRIR UN DIALOGO)
<!-- 305,316(3)316C(1),
     417,
     504A1,510,511A,517A,520A,521D,546,555,558A,558C1,558F1_A,558F1_B-->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  ( ) Opción 1                             |  |  | <-- MaterialRadioButton
|  |  |  ( ) Opción 2                             |  |  | <-- MaterialRadioButton
|  |  |  (•) Opción 3                             |  |  | <-- MaterialRadioButton
|  |  |      +--------------------------+         |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |      | Especifique Opción 3     |         |  |  | <-- TextInputEditText 
|  |  |      +--------------------------+         |  |  |
|  |  |  (•) Opción 4                             |  |  | <-- MaterialRadioButton
|  |  |      +--------------------------+         |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |      | Especifique Opción 4     |         |  |  | <-- TextInputEditText 
|  |  |      +--------------------------+         |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Spinner (Cerrada Unica).
<!-- 301(4),304(4),308(4),558B(Mes),560-A1*, -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- TextInputLayout (ExposedDropdownMenu)
|  |  |  --Seleccione Opción--                  ▼ |  |  | <-- AutoCompleteTextView / Spinner (id: spOptions)
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Spinner con Especifique.
<!-- 559-B* -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- TextInputLayout (ExposedDropdownMenu)
|  |  |  -- Opción 3 --                         ▼ |  |  | <-- AutoCompleteTextView / Spinner (id: spOptions)
|  |  +-------------------------------------------+  |  |
|  |  +-------------------------------------------+  |  | <-- TextInputLayout (OutlinedBox)
|  |  | especifique opción 3                      |  |  | <-- TextInputEditText
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```
### Spinner y Editext activos/inactivos por checkBox
<!-- 529 (1,2,3,4,5), 540(1,2,3,4,5) -->
```text

+------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | 
|  |  |  +------------------------+ +----------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  |--Seleccione Opción-- ▼ | | Escriba..|  |  |  | <-- TextInputEditText 
|  |  |  +------------------------+ +----------+  |  |  |
|  |  |  [ ] Opción 1                             |  |  | <-- MaterialCheckBox (id: cbOption1)
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Especifique,Spinner y Editext activos/inactivos por checkBox
<!-- 529 (6), 540(6) -->
```text

+------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | 
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Especifique....                     |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +------------------------+ +----------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  |--Seleccione Opción-- ▼ | | Escriba..|  |  |  | <-- TextInputEditText 
|  |  |  +------------------------+ +----------+  |  |  |
|  |  |  [ ] Opción 1                             |  |  | <-- MaterialCheckBox (id: cbOption1)
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```
### Radiogroup  con Spinner y Editext activos/inactivos.
<!-- 557 (1,2,3,4,5,6,7) -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | 
|  |  |  +-------------------------------------+  |  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  | (•) Opción 1                        |  |  |  | <-- MaterialRadioButton
|  |  |  | ( ) Opción 2                        |  |  |  | <-- MaterialRadioButton
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +------------------------+ +----------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  |--Seleccione Opción-- ▼ | | Escriba..|  |  |  | <-- TextInputEditText 
|  |  |  +------------------------+ +----------+  |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Especifique con Radiogroup  con Spinner y Editext activos/inactivos.
<!-- 557 (8) -->
```text

+------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | 
|  |  |  +-------------------------------------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  | Especifique....                     |  |  |  | <-- TextInputEditText 
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +-------------------------------------+  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  | (•) Opción 1                        |  |  |  | <-- MaterialRadioButton
|  |  |  | ( ) Opción 2                        |  |  |  | <-- MaterialRadioButton
|  |  |  +-------------------------------------+  |  |  |
|  |  |  +------------------------+ +----------+  |  |  | <-- TextInputLayout (OutlinedBox)
|  |  |  |--Seleccione Opción-- ▼ | | Escriba..|  |  |  | <-- TextInputEditText 
|  |  |  +------------------------+ +----------+  |  |  |
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Buscador con RadioGroup Bloqueador.
<!-- P308C,420 -->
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
|  |  +-------------------------------------------+  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  ( ) Opción 1                             |  |  | <-- MaterialRadioButton
|  |  |  ( ) Opción 2                             |  |  | <-- MaterialRadioButton
|  |  |  ( ) Opción 3                             |  |  | <-- MaterialRadioButton
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Buscador con checkbox Bloqueador.
<!-- P301B -->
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
|  |  +-------------------------------------------+  |  | <-- TextInputLayout (ExposedDropdownMenu)
|  |  |         -- Seleccione Opción  --        ▼ |  |  | <-- AutoCompleteTextView / Spinner (id: spOptions)
|  |  +-------------------------------------------+  |  |
|  |  +-------------------------------------------+  |  | 
|  |  |  [ ] Opción 1                             |  |  | <-- MaterialCheckBox (id: cbOption1)
|  |  |  [ ] Opción 2                             |  |  | <-- MaterialCheckBox (id: cbOption2)
|  |  |  [ ] Opción 3                             |  |  | <-- MaterialCheckBox (id: cbOption3)
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```
### Checkbox bloqueador con buscador.
<!-- P308C -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | <-- TextInputLayout (OutlinedBox)
|  |  |         [ ] Opción 1                      |  |  | <-- TextInputEditText 
|  |  +-------------------------------------------+  |  |
|  |                codigo: 411016                   |  | <-- TextView (id: tvTitleCode,TextSize:14sp)/TextView (id: tvCode,TextSize:14sp)
|  |             +------------------+                |  | <-- MaterialButton
|  |             |      Buscar      |                |  | 
|  |             +------------------+                |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Buscador.
<!-- 401G,558D2 -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |                codigo: 411016                   |  | <-- TextView (id: tvTitleCode,TextSize:14sp)/TextView (id: tvCode,TextSize:14sp)
|  |             +------------------+                |  | <-- MaterialButton
|  |             |      Buscar      |                |  | 
|  |             +------------------+                |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Button Items .
<!-- 401 -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|               +------------------+                    | <-- MaterialButton
|               |      Items       |                    |   
|               +------------------+                    |  
+-------------------------------------------------------+
```

### Button Anexo .
<!-- 314B,401,558(2) -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|               +------------------+                    | <-- MaterialButton
|               |      Anexo       |                    |   
|               +------------------+                    |  
+-------------------------------------------------------+
```
### Button Observación .
<!-- 558D2 -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|               +------------------+                    | <-- MaterialButton
|               |   Observacion    |                    |   
|               +------------------+                    |  
+-------------------------------------------------------+
```

### Anexo con RadioGroup.
<!-- 310A,311(9),312(2),414(2,3,4,6,7,8,9,13A),420 -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |             +------------------+                |  | <-- MaterialButton
|  |             |      Anexo       |                |  | 
|  |             +------------------+                |  |
|  |  +-------------------------------------------+  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  ( ) Opción 1                             |  |  | <-- MaterialRadioButton
|  |  |  ( ) Opción 2                             |  |  | <-- MaterialRadioButton
|  |  |  ( ) Opción 3                             |  |  | <-- MaterialRadioButton
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### otros.
<!-- 559 -->
```text

+-------------------------------------------------------+ <-- MaterialCardView (cornerRadius 12dp)
|  +-------------------------------------------------+  | <-- LinearLayout (vertical u horizontal)
|  |   Título Subpregunta                            |  | <-- TextView (id: tvQuestionSubTitle, bold,TextSize:14sp)
|  |   Subtítulo Subpregunta                         |  | <-- TextView (id: tvSubQuestionSubTitle,TextSize:14sp)
|  |  +-------------------------------------------+  |  | 
|  |  |  +-------------------------------------+  |  |  | <-- RadioGroup(orientation:vertical u horizontal)
|  |  |  | (•) Opción 1                        |  |  |  | <-- MaterialRadioButton
|  |  |  | ( ) Opción 2                        |  |  |  | <-- MaterialRadioButton
|  |  |  +-------------------------------------+  |  |  |
|  |             +------------------+                |  | <-- MaterialButton
|  |             |  Agregar Otros   |                |  | 
|  |             +------------------+                |  |
|  |  +-------------------------------------------+  |  | <-- RecyclerView 
|  |  |  Otros 1              | Editar | Eliminar |  |  | <-- TextView,ImageButton,ImageButton
|  |  +-------------------------------------------+  |  |
|  |  |  ....                                     |  |  |
|  |  +-------------------------------------------+  |  |
|  |  |  Otros N              | Editar | Eliminar |  |  | <-- TextView,ImageButton,ImageButton
|  |  +-------------------------------------------+  |  |
|  +-------------------------------------------------+  |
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



..........................
