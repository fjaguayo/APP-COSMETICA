# Aspectos legales de la app de cosmética

Dec 17, 2026 · @Javier

## Resumen

La app se puede lanzar sin licencia sanitaria si se queda claramente en el terreno cosmético e informativo. El riesgo grande no es la cosmética en sí, sino tres cosas que el plan ya incluye: preguntar por embarazo, acné o alergias (datos de salud), dar consejos personalizados que parezcan diagnóstico, y poner notas de “Bueno / Malo” a productos con marca.

Este documento es una revisión orientativa para España y la UE a fecha de hoy. No sustituye a un abogado; antes de cobrar la primera suscripción conviene que uno especialista en salud digital y protección de datos revise los textos finales.

Los cinco puntos que más importan:

1. **No ser producto sanitario.** Nada de “trata”, “diagnostica”, “cura” ni análisis de fotos de la piel. La app informa sobre ingredientes, no sobre la persona.
2. **Datos de salud con consentimiento explícito.** Embarazo, lactancia, acné, rosácea y alergias son categoría especial del RGPD. Hace falta consentimiento separado, cifrado y una evaluación de impacto.
3. **Puntuaciones defendibles.** Cada nota debe salir de criterios públicos y con fuentes científicas, o una marca puede demandar por denigración.
4. **Avisos prudentes.** Los mensajes sobre embarazo o mezclas de activos deben ser informativos y remitir siempre al médico o farmacéutico.
5. **Suscripción limpia.** Aviso de renovación 15 días antes, baja fácil y, desde enero de 2027, botón de desistimiento.

## La frontera médica: cosmética sí, diagnóstico no

Un software es producto sanitario según la finalidad que le das en la app, la tienda y el marketing, no según cómo funciona por dentro. Así lo explica la guía europea [MDCG 2019-11 rev.1](https://health.ec.europa.eu/latest-updates/update-mdcg-2019-11-rev1-qualification-and-classification-software-regulation-eu-2017745-and-2025-06-17_en) (junio de 2025). Si la app sirve para diagnosticar, tratar o vigilar una enfermedad de una persona concreta, entra en el Reglamento (UE) 2017/745 (MDR). Por la regla 11 eso empieza en clase IIa, que exige organismo notificado, marcado CE y un sistema de calidad. Para un proyecto pequeño eso es inviable, así que la estrategia es no cruzar la línea ([resumen práctico](https://openregulatory.com/mdcg/mdcg-2019-11)).

El acné y la rosácea son afecciones dermatológicas. Preguntar por ellas no convierte la app en sanitaria, pero prometer que la app las mejora sí puede hacerlo.

| Seguro (cosmético / informativo) | Arriesgado (suena a sanitario) |
| --- | --- |
| “Este producto contiene ingredientes que muchas guías desaconsejan durante el embarazo” | “Este producto es peligroso para tu bebé” |
| “Ingredientes a revisar si tienes piel con tendencia acneica” | “Tratamiento para tu acné” o “rutina para curar la rosácea” |
| “Vitamina C y ácido glicólico juntos pueden irritar pieles sensibles” | “Esta mezcla te provocará dermatitis” |
| Análisis de la lista de ingredientes (foto del envase) | Análisis de una foto de tu cara para detectar problemas de piel |
| “Consulta a tu dermatólogo o farmacéutico” | “No necesitas ir al dermatólogo” |

Reglas prácticas para todo el equipo:

- La app analiza **productos e ingredientes**, nunca a la persona. El perfil de piel solo sirve para filtrar avisos.
- Fuera del vocabulario: diagnóstico, tratamiento, cura, terapia, síntoma, paciente, “clínicamente” (salvo cita de un estudio).
- Nada de escanear selfies o lesiones. Eso es justo lo que la MDCG considera software sanitario, y además son datos biométricos.
- El mismo cuidado en la ficha de App Store, Google Play, TikTok e Instagram. La finalidad se juzga también por la publicidad.
- En España, presentarse como si se diera consejo médico puede rozar el intrusismo profesional. Si queréis contenido experto, que lo firme un dermatólogo o farmacéutico colegiado y que se vea su nombre.

## Datos de salud y RGPD

Embarazo, lactancia, acné, rosácea, dermatitis y alergias son datos de salud. El artículo 9 del RGPD los trata como categoría especial, y la única base razonable aquí es el consentimiento explícito. El tipo de piel (grasa, seca, mixta) no es dato de salud por sí solo, así que puede ir en el onboarding normal.

| Dato del onboarding | ¿Dato de salud? | Qué hacer |
| --- | --- | --- |
| Tipo de piel | No | Consentimiento normal o ejecución del contrato |
| Embarazo o lactancia | Sí | Casilla de consentimiento explícito separada, opcional |
| Acné, rosácea, sensibilidad, dermatitis | Sí | Igual que embarazo |
| Alergias a ingredientes | Sí | Igual que embarazo |
| Productos del “neceser virtual” | Indirectamente (revela la condición) | Tratarlos con el mismo nivel de protección |
| Foto del envase (OCR) | No, si no sale nadie | Procesar y no guardar la imagen |

Lo que hay que tener antes de lanzar:

- **Consentimiento explícito y separado** para los datos de salud, con una casilla sin marcar, explicado en lenguaje claro y retirable desde ajustes. La app debe funcionar aunque el usuario no lo dé.
- **Evaluación de impacto (EIPD).** Tratar datos de salud de forma sistemática en una app de consumo entra en los supuestos de la lista de la AEPD. Es un documento interno, pero obligatorio.
- **Edad mínima.** En España el consentimiento propio exige 14 años (LOPDGDD, art. 7). Lo más sencillo es poner 16+ en la tienda y pedir confirmación de edad.
- **Minimización.** No pedir nombre real, fecha de nacimiento ni ubicación si no hacen falta. Guardar el perfil en el dispositivo cuando se pueda.
- **Nada de publicidad con estos datos.** Ni SDKs de anuncios ni analítica que reciban embarazo o condiciones de piel. Apple lo prohíbe expresamente en la [guía 5.1.3](https://developer.apple.com/APP-store/review/guidelines/) y Google Play pide declararlo.
- **Proveedores con contrato.** Hosting, OCR en la nube, analítica o un modelo de IA son encargados del tratamiento. Necesitan contrato del artículo 28 y, si están fuera de la UE, garantías para la transferencia.
- **Política de privacidad propia**, visible en la tienda y dentro de la app, tal como pide la [nota técnica de la AEPD sobre apps de salud y bienestar](https://www.aepd.es/prensa-y-comunicacion/notas-de-prensa/la-aepd-publica-unas-directrices-orientadas-aplicaciones).
- **Seguridad.** Cifrado en tránsito y en reposo, borrado real al dar de baja la cuenta y un procedimiento para notificar brechas a la AEPD en 72 horas.

La opción más limpia: guardar embarazo, alergias y condiciones solo en el móvil del usuario y hacer los cruces de ingredientes en local. Si esos datos nunca llegan al servidor, buena parte del riesgo desaparece.

## Puntuaciones, marcas y vídeos en tiendas

Poner “Malo” a un producto con nombre y marca es legal si la nota se apoya en criterios objetivos y públicos. Si no, la marca puede demandar por denigración o práctica engañosa (Ley de Competencia Desleal, arts. 5, 9 y 10).

El precedente es Yuka en Francia. En 2021 varios tribunales de comercio la condenaron por denigrar embutidos con nitritos y le obligaron a quitar las etiquetas “riesgo elevado” ([Que Choisir](https://www.quechoisir.org/actualite-nitrites-yuka-condamnee-pour-denigrement-des-charcutiers-n94788)). En diciembre de 2022 la Cour d’appel d’Aix-en-Provence le dio la razón porque pudo justificar la nota con un informe de la agencia sanitaria francesa ([Économie Matin](https://www.economiematin.fr/nitrites-charchuterie-yuka-cour-appel-decision)). La lección: gana quien puede enseñar la fuente científica de cada nota.

Cómo blindar el sistema de puntuación:

- Publicar la metodología en una página dentro de la app: qué ingredientes restan, por qué y con qué fuente (Reglamento (CE) 1223/2009 y sus anexos, opiniones del SCCS, AEMPS).
- Calificar el ingrediente, no la marca. Mejor “contiene X, que el SCCS limita a Y%” que “producto tóxico”.
- Evitar palabras como tóxico, veneno, cancerígeno o “puro marketing” en la propia app.
- Habilitar un canal para que las marcas pidan correcciones y responder rápido. Si la base de datos tiene un error, corregirlo.
- Si la app recomienda “alternativas más baratas” y cobra comisión por afiliación, hay que decirlo claramente. Si no, es publicidad encubierta.

Sobre los vídeos en Sephora, Primor, Druni o Mercadona del plan de marketing hay tres cuidados. Grabar dentro de una tienda requiere su permiso; sin él te pueden echar y pedir que retires el vídeo. Si sale gente reconocible, necesitas su consentimiento por el derecho a la propia imagen. Y decir que un producto concreto es “puro marketing” en un vídeo promocional es publicidad comparativa, que solo es lícita si es objetiva y verificable. Es más seguro grabar en casa con productos comprados y hablar de ingredientes, no de marcas.

## Responsabilidad por los avisos

El punto más delicado es el contrario a la denigración: decirle a una embarazada que un producto es seguro y que no lo sea. Un “sin conflictos” o “apto para embarazo” equivocado puede acabar en una reclamación por daños. Por eso la app nunca debería dar luz verde, solo avisar de lo que encuentra.

- Nunca “apto para embarazo” ni “100% seguro”. En su lugar: “No hemos encontrado ingredientes de nuestra lista de vigilancia para embarazo”. Y enlazar esa lista.
- Cada aviso de embarazo, lactancia o alergia termina con “Consulta con tu médico o farmacéutico”. Apple lo pide en la [guía 1.4.1](https://developer.apple.com/APP-store/review/guidelines/).
- El OCR se equivoca. Mostrar siempre el texto leído para que el usuario lo compruebe y avisar de que puede haber errores de lectura.
- Los datos de Open Beauty Facts los sube la comunidad y pueden estar desactualizados. Indicarlo y mostrar la fecha de la ficha.
- Las reglas de conflictos (vitamina C con ácidos, retinol con exfoliantes) deben tener fuente documentada y revisión periódica, a ser posible validada por un farmacéutico o dermatólogo.
- Guardar un registro de versiones de la base de reglas. Si hay una reclamación, sirve para demostrar qué decía la app ese día.

Un aviso legal en los términos ayuda, pero no exime de todo: frente a consumidores no se puede excluir la responsabilidad por negligencia. Lo que protege de verdad es cómo están redactados los mensajes. Cuando haya ingresos, vale la pena un seguro de responsabilidad civil profesional que cubra contenido digital.

## Suscripciones y consumidores

La versión PRO (4,99 €/mes o 29,99 €/año con 7 días gratis) es un contrato a distancia con consumidores. Si se vende con la compra integrada de Apple o Google, la tienda gestiona el cobro, la cancelación y los reembolsos, lo que quita bastante trabajo. Si algún día se vende desde una web (Stripe u otro), todo lo de abajo pasa a ser responsabilidad directa vuestra.

- **Precio claro antes de la prueba.** En la pantalla de pago: precio tras los 7 días, periodicidad y cómo cancelar. Nada de casillas premarcadas.
- **Aviso de renovación.** La Ley 10/2025 de servicios de atención a la clientela obliga a avisar al menos 15 días antes de cobrar una renovación ([nota del Ministerio de Consumo](https://www.dsca.gob.es/ca/consumo/nota-informativa-nueva-regulacion-suscripciones-ley-servicios-atencion-clientela)). Esto pesa sobre todo en el plan anual.
- **Baja fácil.** Cancelar tiene que ser tan sencillo como suscribirse.
- **Desistimiento.** El usuario tiene 14 días para desistir. En contenido digital se pierde ese derecho solo si, antes de empezar, acepta expresamente que empiece ya y reconoce que pierde el desistimiento. Si se vende fuera de las tiendas, el RDL 44/2026 exige un botón “desistir del contrato aquí” desde el 25 de enero de 2027 ([Sepin](https://blog.sepin.es/blog/2026/12/02/rdl-44-2026-novedades-trlgdcu-desistimiento-online/)).
- **Textos obligatorios.** Aviso legal con los datos del titular (LSSI), términos y condiciones, política de privacidad y política de cookies o SDKs.
- **Reseñas.** No inventar ni comprar valoraciones, y no ofrecer PRO gratis a cambio de cinco estrellas.

Para facturar hace falta estar dado de alta como autónomo o tener una sociedad. Ese titular es quien aparece en el aviso legal y quien responde de todo lo anterior.

## Datos de terceros e IA

Open Beauty Facts se puede usar en una app de pago, pero con condiciones ([licencias de OBF](https://es-ca.openbeautyfacts.org/data)):

| Qué | Licencia | Obligación práctica |
| --- | --- | --- |
| Base de datos | ODbL 1.0 | Atribución visible con enlace a OBF y a la licencia |
| Datos de cada producto | DbCL 1.0 | Libre uso |
| Fotos de productos | CC BY-SA 3.0 | Atribución y compartir igual; pueden contener logos con marca registrada |
| Base propia derivada de OBF | ODbL (share-alike) | Si la usáis públicamente, hay que ofrecer esa base adaptada con la misma licencia |

El share-alike importa: si mezcláis OBF con productos añadidos por vuestros usuarios y lo usa la app, esa base combinada tendría que poder compartirse. Vuestras reglas de puntuación y de conflictos sí pueden quedarse cerradas. Lo más práctico es contribuir de vuelta a OBF los productos nuevos que se escaneen.

Sobre la IA: si usáis un modelo para leer el INCI o explicar ingredientes, el Reglamento de IA no la considera de alto riesgo para este uso. Si hay un chat o textos generados, hay que decir que se habla con una IA, y el proveedor (OpenAI, Google, Anthropic…) es un encargado del tratamiento con su contrato. No enviarle nunca los datos de salud si no hace falta para la respuesta.

## Checklist antes de lanzar

- [ ] Revisar todos los textos de la app y de la tienda contra la tabla de frases seguras y arriesgadas
- [ ] Separar en el onboarding los datos de salud con consentimiento explícito opcional
- [ ] Decidir si los datos de salud se quedan solo en el móvil
- [ ] Redactar la evaluación de impacto (EIPD) y el registro de actividades de tratamiento
- [ ] Firmar contratos de encargado con hosting, OCR, analítica e IA
- [ ] Quitar SDKs de publicidad o asegurarse de que no reciben datos de salud
- [ ] Publicar la metodología de puntuación con sus fuentes
- [ ] Pedir a un farmacéutico o dermatólogo que valide la lista de embarazo y las reglas de conflictos
- [ ] Añadir “consulta con tu médico o farmacéutico” a cada aviso sensible
- [ ] Atribución a Open Beauty Facts y ODbL visible en la app
- [ ] Aviso legal, términos, privacidad y cookies/SDKs
- [ ] Pantalla de pago con precio tras la prueba y aviso de renovación 15 días antes
- [ ] Edad mínima en la tienda (16+) y confirmación en el registro
- [ ] Revisión final de un abogado de salud digital y protección de datos

## Fuentes

- [Comisión Europea: MDCG 2019-11 rev.1](https://health.ec.europa.eu/latest-updates/update-mdcg-2019-11-rev1-qualification-and-classification-software-regulation-eu-2017745-and-2025-06-17_en)
- [OpenRegulatory: resumen de MDCG 2019-11](https://openregulatory.com/mdcg/mdcg-2019-11)
- [AEPD: directrices para apps de salud y bienestar](https://www.aepd.es/prensa-y-comunicacion/notas-de-prensa/la-aepd-publica-unas-directrices-orientadas-aplicaciones)
- [Apple: App Review Guidelines](https://developer.apple.com/APP-store/review/guidelines/)
- [Que Choisir: Yuka condenada en 2021](https://www.quechoisir.org/actualite-nitrites-yuka-condamnee-pour-denigrement-des-charcutiers-n94788)
- [Économie Matin: Yuka gana en apelación](https://www.economiematin.fr/nitrites-charchuterie-yuka-cour-appel-decision)
- [Ministerio de Consumo: renovación de suscripciones](https://www.dsca.gob.es/ca/consumo/nota-informativa-nueva-regulacion-suscripciones-ley-servicios-atencion-clientela)
- [Sepin: RDL 44/2026 y desistimiento online](https://blog.sepin.es/blog/2026/12/02/rdl-44-2026-novedades-trlgdcu-desistimiento-online/)
- [Open Beauty Facts: licencias de datos](https://es-ca.openbeautyfacts.org/data)
