# Informes de la práctica profesional

**Proyecto:** Diseño e implementación de una galería 3D interactiva con realidad aumentada en la plataforma fabOS del FabLab EAN

**Estudiante:** Sergio García Bonilla · Ingeniería de Sistemas, Universidad EAN

**Tutora académica:** Carmen Elizabeth Chaparro · **Tutor empresarial:** Camilo Rodríguez Cadena

**Galería publicada:** https://fablabean.com/galeria-3d

## Informes de práctica

| Archivo | Contenido |
| --- | --- |
| [1er_informe_practica_profesional_Galeria_3D.docx](1er_informe_practica_profesional_Galeria_3D.docx) | Primer informe: necesidades, problema, objetivos SMART, metodología y primeros avances. |
| [2do_informe_practica_profesional_Galeria_3D.docx](2do_informe_practica_profesional_Galeria_3D.docx) | Segundo informe: diagnóstico, alternativas de solución, avances e indicadores. |
| [3er_informe_practica_profesional_Galeria_3D.docx](3er_informe_practica_profesional_Galeria_3D.docx) | Tercer informe (informe final, versión del 18/12/2026 según la plantilla de la Universidad EAN): propuesta de solución, producto, plan de acción, conclusiones, aportes futuros y anexos con las pruebas, la trazabilidad, los manuales de usuario y de administrador, la instalación y los modelos del FabLab. |

## Documentos paso a paso

| Archivo | Contenido |
| --- | --- |
| [1_Desarrollo_galeria_3D_y_visor_en_el_navegador.docx](documentos-paso-a-paso/1_Desarrollo_galeria_3D_y_visor_en_el_navegador.docx) | Desarrollo de la galería 3D y del visor integrado en el navegador. |
| [2_Realidad_aumentada_galeria_3D_paso_a_paso.docx](documentos-paso-a-paso/2_Realidad_aumentada_galeria_3D_paso_a_paso.docx) | Implementación de la realidad aumentada en la Galería 3D. |
| [3_Preparacion_modelos_3D_tiempo_real.docx](documentos-paso-a-paso/3_Preparacion_modelos_3D_tiempo_real.docx) | Preparación e integración de los modelos 3D para su visualización en tiempo real. |
| [4_Implementacion_galeria_3D_pagina_web_paso_a_paso.docx](documentos-paso-a-paso/4_Implementacion_galeria_3D_pagina_web_paso_a_paso.docx) | Implementación de la Galería 3D en la página web del FabLab EAN. |
| [5_Entrega_final_galeria_3D_paso_a_paso.docx](documentos-paso-a-paso/5_Entrega_final_galeria_3D_paso_a_paso.docx) | Versión funcional y entrega final, con las instrucciones de uso y de despliegue. |

La documentación técnica del módulo está en [docs/GALERIA-3D.md](../docs/GALERIA-3D.md).

## Cambios en el código después de la entrega

`public/3d/procesar/importar.js`: los modelos FBX que traen piezas con varios materiales y sin grupos de caras (por ejemplo, los vidrios y muros de la casa del FabLab) no se dibujaban ni se exportaban y el panel se detenía con “La geometría exportada no coincide con la optimizada”. Ahora esas piezas quedan con su primer material. Probado el 17/12/2026 con los cinco modelos FBX del laboratorio.
