# Planilla de asistencia

- **Enlace a Google Sheets (cualquier persona con el enlace puede ver):**
- https://docs.google.com/spreadsheets/d/1SkzzxKJkMfVeZkon3l1UGbP5BlvPGaRNsKAU3rwY6xg/edit?usp=sharing
- **Archivo subido:** `02-datos/planilla.xlsx`

## Hojas incluidas
1. Datos
2. Clasificación
3. Resumen del curso
4. Plan de contactos

## Fórmulas principales utilizadas
-- Hoja 2: Clasificación
- A2:  =Datos!A2
B2:  =Datos!B2+Datos!C2
C2:  =(20-B2)/20
D2:  =SI(C2>=0,9;"Sin alerta";SI(C2>=0,8;"Seguimiento";"Intervención"))
E2:  =SI(Datos!D2>=5;"SI";"")
F2:  =Datos!E2
- Hoja 3: Resumen del Curso
- Asistencia promedio:
=PROMEDIO(Clasificación!C2:C29)

Sin alerta:
=CONTAR.SI(Clasificación!D2:D29;"Sin alerta")

Seguimiento:
=CONTAR.SI(Clasificación!D2:D29;"Seguimiento")

Intervención:
=CONTAR.SI(Clasificación!D2:D29;"Intervención")

Ausencias justificadas:
=SUMA(Datos!B2:B29)

Ausencias injustificadas:
=SUMA(Datos!C2:C29)

Con alerta de puntualidad:
=CONTAR.SI(Clasificación!E2:E29;"SI")

Seguimiento o Intervención sin contacto:
=CONTAR.SI.CONJUNTO(Clasificación!D2:D29;"Seguimiento";Clasificación!F2:F29;"No")+CONTAR.SI.CONJUNTO(Clasificación!D2:D29;"Intervención";Clasificación!F2:F29;"No")

-Hoja 4: Plan de Contactos
=SORT(FILTER(Clasificación!A2:F29;(Clasificación!D2:D29<>"Sin alerta")*(Clasificación!F2:F29="No"));4;TRUE;3;TRUE)
G2:  =SI(D2="";"";SI(D2="Intervención";"1 - Alta";"2 - Media"))
H2:  =SI(D2="";"";"Preceptor/a")
I2:  =SI(D2="";"";SI(D2="Intervención";FECHA(2026;12;9);FECHA(2026;12;16)))

-

## Gráfico
Qué muestra:
Concepto	Fórmula
Asistencia promedio	87%
Sin alerta	16
Seguimiento	7
Intervención	5
Ausencias justificadas	30
Ausencias injustificadas	45
Con alerta de puntualidad	4
Segumiento/Internvención/sin contacto	8
