# test-mss-tema2<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Test Tema 1 — MSS (uno por uno, corrección automática)</title>
<style>
  :root{
    --bg:#f4f6fb; --card:#fff; --accent:#1565c0; --muted:#6b7280;
    font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, Arial;
  }
  body{background:var(--bg); margin:0; padding:20px; color:#0f1724;}
  .wrap{max-width:920px;margin:20px auto;}
  .card{background:var(--card); border-radius:12px; padding:22px; box-shadow:0 8px 30px rgba(15,23,42,0.06);}
  h1{margin:0 0 8px;font-size:1.2rem}
  .progress{color:var(--muted); margin-bottom:10px}
  .question{font-weight:700;margin:12px 0;font-size:1.05rem}
  .choices{margin:12px 0}
  .choice{display:block;margin:8px 0;padding:12px;border-radius:10px;border:1px solid #e6e9ef;background:#fbfdff;cursor:pointer}
  .choice input{margin-right:10px}
  .controls{display:flex;gap:8px;align-items:center;margin-top:14px;flex-wrap:wrap}
  button{background:var(--accent);color:#fff;border:0;padding:10px 14px;border-radius:10px;cursor:pointer}
  button.secondary{background:#fff;color:#111;border:1px solid #e6e9ef}
  .feedback{margin-top:12px;font-weight:700}
  .correct{color:green}
  .wrong{color:#cc1f1f}
  .score{font-size:1.05rem;margin-top:12px}
  .bottom-note{color:var(--muted);font-size:0.9rem;margin-top:10px}
  .hide{display:none}
  .answer-correct {margin-top:8px;color:#0b6b29;font-weight:700}
  .answer-wrong {margin-top:8px;color:#9b1f1f;font-weight:700}
  .btn-ghost{background:transparent;border:1px dashed #cbd5e1;color:#0b1220;padding:8px 10px;border-radius:8px}
  .progressbar{height:10px;background:#e6eefc;border-radius:8px;overflow:hidden;margin-top:8px}
  .progressbar > i{display:block;height:100%;background:linear-gradient(90deg,#60a5fa,#7c3aed);width:0%}
  footer{margin-top:18px;color:var(--muted);font-size:0.85rem}
  .disabled {opacity:0.6; pointer-events:none;}
</style>
</head>
<body>
  <div class="wrap card">
    <h1>Test — Tema 1 (MSS)</h1>
    <div class="progress" id="progressText">Pregunta 1 de 104</div>
    <div class="progressbar" aria-hidden="true"><i id="progressFill"></i></div>

    <div id="quizArea"></div>

    <div class="controls">
      <button id="prevBtn" class="secondary btn-ghost">Anterior</button>
      <button id="nextBtn">Siguiente</button>
      <button id="finishBtn" class="secondary hide">Finalizar test</button>
      <div style="margin-left:auto">
        <button id="restartBtn" class="secondary">Reiniciar test</button>
      </div>
    </div>

    <div id="feedback" class="feedback"></div>
    <div id="finalScore" class="score hide"></div>
    <div class="bottom-note">Al seleccionar una opción se corrige inmediatamente y se muestra la respuesta correcta si te equivocas. Usa "Siguiente" para avanzar.</div>
    <footer>Archivo generado automáticamente — revisa las respuestas si quieres ajustar alguna.</footer>
  </div>

<script>
/* Preguntas (tal como me las facilitaste). answer = índice 0-based */
const questions = [
  {q: "1. En 1934 el principal hito de la educación vial fue:", choices:["Ley Orgánica de Ordenación General del Sistema Educativo","Código de la Circulación","Ley Orgánica de Educación"], answer:1},
  {q: "2. ¿Cuáles son las áreas de la Educación Secundaria Obligatoria en las que se puede aplicar la Educación Vial?", choices:["Educación física, física y química y geografía e historia","Biología y geología y tecnología","Todas son correctas"], answer:2},
  {q: "3. ¿Cuáles son algunos de los objetivos que persigue la nueva movilidad?", choices:["Segura y sostenible","No persigue ningún nuevo objetivo","No utilizar elementos reflectantes durante la noche"], answer:0},
  {q: "4. ¿Nuestra movilidad debe ser?", choices:["Segura, sostenible, conectada, inclusiva","Rápida, individual, competitiva y costosa.","Impulsiva, desorganizada, dependiente y contaminante."], answer:0},
  {q: "5. ¿Cuál de estos factores se debe al factor humano?", choices:["Vía en mal estado","Vehículo sin mantenimiento","Problema en los frenos del vehículo"], answer:1},
  {q: "6. Los niños y niñas de educación infantil actúan en las vías públicas como:", choices:["Peatones y conductores","Peatones y acompañantes","No actúan de ninguna manera"], answer:1},
  {q: "7. ¿Qué infracción es la más habitual en los peatones?", choices:["Atravesar la calzada antirreglamentariamente","Circular por la acera","Escuchar música"], answer:0},
  {q: "8. ¿Cuál fue la primera legislación vial en España que reguló la circulación de vehículos por las carreteras?", choices:["El código de la Circulación de 1934.","El Reglamento para el Servicio de Coches Automóviles por las Carreteras del Estado de 1900.","La ley general de Educación de 1970."], answer:1},
  {q: "9. ¿Cuál de estas definiciones pertenece a la de MVP?", choices:["Vehículos de una o más ruedas dotadas de una única plaza propulsados exclusivamente por motores eléctricos.","Vehículos destinados al transporte de mercancías pesadas por carretera.","Vehículos con motor de combustión interna destinados al transporte colectivo de personas."], answer:0},
  {q: "10. La Ley General 14/1970, de Educación y Financiamiento de la Reforma Educativa, incluía la Educación vial como:", choices:["Una asignatura independiente.","Un contenido transversal en diferentes materias.","Un curso optativo para conductores."], answer:1},
  {q: "11. Los vehículos de movilidad personal tienen prohibido circular…", choices:["Por vías interurbanas","Por la acera","Todas son correctas"], answer:2},
  {q: "12. ¿Qué efecto negativo tiene la tecnología sobre la seguridad del peatón?", choices:["Aumenta su visibilidad al usar dispositivos electrónicos.","Disminuye su capacidad de reacción al conducir.","Reduce su atención al tráfico cuando utiliza dispositivos móviles al caminar."], answer:2},
  {q: "13. ¿Cuál es una de las infracciones más habituales del peatón en vías interurbanas?", choices:["Cruzar por pasos de peatones sin mirar.","No usar elementos reflectantes durante el crepúsculo o la noche.","Caminar por el lado derecho de la calzada."], answer:1},
  {q: "14. Los pasajeros de un autobús deben ser capaces de localizar e identificar…", choices:["Situación del martillo de emergencia.","Ambas son correctas.","La situación de las puertas y ventanas de salida de emergencia."], answer:1},
  {q: "15. ¿Cuáles son los beneficios asociados al uso de la bicicleta?", choices:["Salud, movilidad, economía, medioambiente y equidad.","Salud, movilidad y medioambiente.","Ninguna es correcta."], answer:0},
  {q: "16. ¿Cuáles son los objetivos de las intervenciones en educación vial destinadas a los pasajeros que deben contemplar?", choices:["Abstenerse de arrojar objetos, colillas… etc. a la vía.","Valorar la importancia de la regla PAS en un siniestro vial.","Ambas son correctas."], answer:2},
  {q: "17. ¿Por qué son vulnerables los conductores de vehículos de 2 ruedas?", choices:["Tienen mayor probabilidad de lesiones o de muerte en caso de accidente.","Simplemente tienen mayor probabilidad de lesiones.","A la hora de circular cometen más imprudencias."], answer:0},
  {q: "18. ¿Qué se considera población joven?", choices:["Entre 15 y 40 años.","Entre 15 y 20 años.","Entre 15 y 29 años."], answer:2},
  {q: "19. Principales causas de los accidentes.", choices:["B y C son correctas.","Exceso de velocidad, alcohol y drogas.","Falta de experiencia y no respetar las normas."], answer:0},
  {q: "20. ¿Quiénes pertenecen al principal grupo vulnerable?", choices:["Niños, jóvenes y personas mayores como conductores y como peatones.","Niños y jóvenes como peatones.","Únicamente los niños."], answer:0},
  {q: "21. ¿Cuáles de estos grupos son más vulnerables?", choices:["Ciclistas, conductores de motocicletas y ciclomotores.","Ciclistas y conductores de ciclomotores.","Conductores de ciclomotores y motocicletas."], answer:0},
  {q: "22. Principal causa de mortalidad en accidentes de motocicletas y ciclomotores", choices:["No llevar casco.","Exceso de velocidad.","Imprudencias."], answer:0},
  {q: "23. ¿Qué porcentaje de minusvalías producidas en España está relacionada con accidentes de tráfico?", choices:["45%.","40%.","50%."], answer:0},
  {q: "24. ¿Hacia dónde va dirigida la movilidad sostenible en nuestra sociedad para una buena integración de todos?", choices:["Hacia una movilidad segura, sostenible, conectada, inclusiva y eficiente.","Hacia una movilidad, segura, eficiente, rápida y contaminante.","Hacia una movilidad sostenible, con vehículos eléctricos, con vías de acceso rápido sin limitación de velocidad."], answer:0},
  {q: "25. ¿Cuál de estas respuestas sería la correcta para los peatones?", choices:["Evitar el uso de dispositivos digitales en situaciones que requieran especial atención.","Utilizar elementos de alta visibilidad en vías interurbanas.","No tomar conciencia de la vulnerabilidad ante un siniestro vial.","Todas son correctas."], answer:3},
  {q: "26. La actual movilidad tiene unos impactos inaceptables y que es urgente reconducirlos hacia formas más sostenibles.", choices:["VERDADERO","FALSO"], answer:0},
  {q: "27. ¿Cómo ha influido la tecnología en la atención de los peatones durante su transcurso por la vía?", choices:["POSITIVAMENTE","NEGATIVAMENTE","NO HA INFLUIDO"], answer:1},
  {q: "28. ¿En qué porcentajes de tiempo se reduce un desplazamiento urbano de un ciclomotor comparado con un turismo?", choices:["entre un 10% y un 20%","entre un 50% y un 70%","entre un 80% y 90%"], answer:1},
  {q: "29. ¿En qué fecha se aprobó el Código de la Circulación?", choices:["1934","1964","1932"], answer:0},
  {q: "30. La ley Orgánica 9/1995 ¿Mantiene el criterio de incorporar la Educación vial como parte transversal de las enseñanzas?", choices:["VERDADERO","FALSO"], answer:0},
  {q: "31. Una conducción satisfactoria se hace cumpliendo con las necesidades y expectativas de los ciudadanos", choices:["verdadero","falso"], answer:0},
  {q: "32. Una de las ventajas del ciclomotor es:", choices:["velocidad","bajo precio y consumo","Dificultad de aparcamiento"], answer:1},
  {q: "33. Una de las tareas del pasajero es:", choices:["poner música","No limitar la visión del conductor","dormir hasta llegar al destino"], answer:1},
  {q: "34. ¿De los siguientes porcentajes cual corresponde a los siniestros viales debidos al factor humano?", choices:["70%","90%","40%"], answer:1},
  {q: "35. ¿Por qué motivo puede un conductor tener sus capacidades básicas de conducción mermadas?", choices:["exceso de velocidad","asfalto en mal estado","alcohol, drogas, fármacos…"], answer:2},
  {q: "36. ¿Por dónde pueden circular los VMP?", choices:["travesías, autopista y autovía.","aceras","vía urbana excepto pasos inferiores."], answer:2},
  {q: "37. ¿Qué beneficios están asociados al incremento del uso de las bicicletas?", choices:["salud y movilidad","cansancio","agotamiento mental"], answer:0},
  {q: "38. Según los últimos cambios normativos intentan aumentar la protección del ciclista, bajando la velocidad a:", choices:["35 km/h","30 km/h","40 km/h"], answer:1},
  {q: "39. ¿De quién es la responsabilidad en la seguridad vial?", choices:["De todas las personas que intervienen en los desplazamientos de las calles y las carreteras.","conductores","peatones y ciclistas"], answer:0},
  {q: "40. Concluimos que la Educación Vial debe:", choices:["Producirse a lo largo de todo el ciclo vital.","No debe tener en cuenta el perfil del destinatario.","Solo es útil para los niños menores de 8 años."], answer:0},
  {q: "41. ¿Qué debe aprender un bebé de 0-5 años?", choices:["La movilidad segura y sostenible.","Utilización de sistemas de retención infantil.","Actualizarse respecto a cambios en normas de seguridad."], answer:1},
  {q: "42. ¿Qué deben aprender los usuarios de 60 o más años?", choices:["Adquisición y revisión de condiciones psicofísicas.","Utilización de sistemas de retención infantil.","Elección de hábitos de ocio y primeros consumos de alcohol y otras sustancias."], answer:0},
  {q: "43. ¿Qué reglamento se escribió en 1900?", choices:["Código de la Circulación.","Reglamento para el servicio de coches automóviles por las Carreteras del Estado.","Reglamento de la Participación, Evaluación y Gobierno de los Centros Docentes."], answer:1},
  {q: "44. Se dice en el Código de la Circulación, que el profesorado de todas las escuelas y colegios…", choices:["Están obligados a enseñar a sus alumnos las reglas generales de la Circulación","No están obligados a enseñar a sus alumnos las reglas generales de la Circulación.","Ninguna es correcta."], answer:0},
  {q: "45. La Educación Vial en la Movilidad Sostenible persigue, entre otras, ser:", choices:["Segura, Sostenible, Inclusiva y Saludable.","Barata, Rápida y Segura.","Amable, Conectada y basada en el transporte público."], answer:0},
  {q: "46. ¿Cómo puede prevenir un peatón posibles accidentes?", choices:["El peatón no puede hacer nada para prevenir un accidente.","Usando gafas de sol entre el ocaso del sol y la salida de este.","Evitando el uso de dispositivos digitales en situaciones que requieran de especial atención al tráfico."], answer:2},
  {q: "47. Factor desencadenante más habitual en un siniestro vial", choices:["Factor humano.","Factor vía.","Factor vehículo."], answer:0},
  {q: "48. Respecto a los Vehículos de Movilidad Personal (VMP):", choices:["Por diseño, su velocidad está comprendida entre 5 y 55 km/h.","Su circulación por las aceras está prohibida.","Pueden transportar conductor y pasajero siempre que este vaya a horcajadas sobre el manillar."], answer:1},
  {q: "49. ¿Debe seguir alguna norma de educación vial una persona usuaria como pasajero?", choices:["Debe conocer la forma más segura para esperar, acceder y bajarse de un vehículo.","Debe entretener y animar al conductor con música a alto volumen, para evitar la aparición de distracciones y sueño.","El pasajero no debe seguir ninguna norma de educación vial, ya que son responsabilidad exclusiva del conductor del vehículo."], answer:0},
  {q: "50. En cuanto al uso del transporte colectivo, de acuerdo a la Ley 1/2014 de Transporte de Viajeros por Carretera está prohibido…", choices:["Ir de pie, siempre.","Atender las indicaciones que formule el personal de la empresa titular de la concesión o autorización.","Hacer uso, sin causa justificada, de cualquiera de los mecanismos de seguridad o socorro instalados en el vehículo para casos de emergencia."], answer:2},
  {q: "51. En la “Estrategia Estatal por la Bicicleta” se detalla que su uso produce beneficios de carácter…", choices:["Vital, social y local.","Equitativo, Medioambiental y Económico.","Únicamente medioambiental."], answer:1},
  {q: "52. ¿Cuáles son las ventajas de tener un ciclomotor?", choices:["Facilidad de aparcamiento y su capacidad de poder filtrarse entre los coches en casos de atasco.","Su motor al ocupar menos espacio tiene más capacidad y menos peso para arrancar.","Tiene menos probabilidad de siniestros viales porque esquiva las amenazas."], answer:0},
  {q: "53. ¿Para circular con mayor seguridad dentro de un ciclomotor?", choices:["Es obligatorio el uso de los dos espejos retrovisores.","Se debe llevar una rueda de repuesto en la parte trasera en caso de accidente.","Manejar adecuadamente el vehículo y sus mandos y conseguir una utilización responsable del vehículo."], answer:2},
  {q: "54. ¿Quiénes pertenecen al principal grupo vulnerable?", choices:["los niños solamente.","Los niños y los jóvenes como peatones.","Los niños, los jóvenes y las personas mayores como conductores y como peatones."], answer:2},
  {q: "55. ¿A quién podemos considerar también grupos vulnerables?", choices:["A los ciclistas y conductores de ciclomotores.","A los conductores de ciclomotores y motocicletas.","A los ciclistas, conductores de motocicletas y ciclomotores."], answer:2},
  {q: "56. ¿Por qué se consideran grupos vulnerables a los conductores de vehículos de dos ruedas?", choices:["Porque a la hora de circular cometen más imprudencias.","Porque debido al transporte que usan tienen mayor probabilidad de lesiones únicamente.","Porque debido al transporte que usan tienen mayor probabilidad de lesiones o de muerte en caso de accidente."], answer:2},
  {q: "57. ¿Qué porcentaje de víctimas mortales tiene la población joven?", choices:["Cerca del 30%","Cerca del 35%.","Cerca del 40%."], answer:1},
  {q: "58. ¿A qué se considera población joven?", choices:["A las edades comprendidas entre 15 y 25 años.","A las edades comprendidas entre 15 y 29 años.","A las edades comprendidas entre 15 y 35 años."], answer:1},
  {q: "59. Aproximadamente, ¿qué porcentaje de minusvalías que se producen en España está relacionada con los accidentes de tráfico?", choices:["40%","45%","50%"], answer:1},
  {q: "60. ¿Dónde se suelen dar más accidentes?", choices:["En las rectas","En los cambios de rasante","En las grandes ciudades y sus alrededores"], answer:2},
  {q: "61. ¿Cuándo suelen producirse más accidentes?", choices:["En periodos estivales","A primera hora de la mañana","Las vísperas de los fines de semana"], answer:0},
  {q: "62. ¿Cuáles son las principales causas de los accidentes?", choices:["El exceso de velocidad, alcohol y drogas.","La falta de experiencia y no respetar las normas.","Ambas respuestas son correctas."], answer:2},
  {q: "63. ¿Por qué tienen menos accidentes las personas mayores cuando van con niños?", choices:["Porque intentan no cometer imprudencias para dar buen ejemplo.","Porque los niños les alertan de los peligros.","Porque tienen mejor visión periférica."], answer:0},
  {q: "64. ¿Por qué es más fácil que fallezca un peatón en carreteras?", choices:["Por las altas velocidades.","Porque cometen más imprudencias.","Porque circulan por lugares inapropiados.","Todas son correctas"], answer:3},
  {q: "65. ¿Cuál es una de las principales causas de mortalidad en los accidentes de motocicletas y ciclomotores?", choices:["El exceso de velocidad.","El no llevar casco.","Las imprudencias."], answer:1},
  {q: "66. Un peatón es un actor más en la convivencia vial, por tanto, debe cumplir ciertas normas: ¿Cuál sería la correcta?", choices:["Evitar el uso de dispositivos digitales en situaciones que requieran de especial atención","Utilizar elementos de alta visibilidad en vías interurbanas","No tomar conciencia de la vulnerabilidad ante un siniestro vial","Todas son correctas"], answer:3},
  {q: "67. En el caso del transporte público, ¿qué normas son sancionables? (elige la correcta)", choices:["Manipular, forzar o impedir el funcionamiento de los mecanismos de apertura","Hacer uso, sin causa justificada, de cualquiera de los mecanismos de seguridad o socorro instalados en el vehículo para casos de emergencia","Abandonar o acceder al vehículo fuera de las paradas establecidas al efecto...","Todas son correctas"], answer:3},
  {q: "68. Marca cuales son los beneficios asociados al incremento del uso de la bicicleta:", choices:["Salud, movilidad, medioambiente, equidad (detalles)","Solo Salud y Movilidad","Ninguno"], answer:0},
  {q: "69. ¿Qué es la Educación Vial?", choices:["Enseñar solo a conducir.","Fomentar hábitos seguros, responsables y respetuosos en la vía.","Aprender las señales de tráfico de memoria."], answer:1},
  {q: "70. ¿Qué valor trata principalmente la Educación Vial?", choices:["Ético y moral.","Económico.","Deportivo."], answer:0},
  {q: "71. ¿Cuando hablamos de que la nueva movilidad debe ser “sostenible”, a qué nos referimos?", choices:["Minimizar el gasto energético y los recursos necesarios para realizar cualquier desplazamiento.","Satisfacer las necesidades de la sociedad actual, pero sin afectar de forma desfavorable e irreversible a las futuras generaciones.","Invitar al disfrute de los desplazamientos hasta llegar a los destinos elegidos."], answer:1},
  {q: "72. ¿Cuando hablamos de que la nueva movilidad debe ser “eficiente”, a qué nos referimos?", choices:["Facilitar una movilidad universal, adaptándose a las necesidades de todas las personas.","Evitar enfermedades y muertes por respirar humos tóxicos y contaminantes.","Minimizar el gasto energético y los recursos necesarios para realizar cualquier desplazamiento."], answer:2},
  {q: "73. Entre los beneficios que encontramos por el uso de la bicicleta encontramos…", choices:["Salud, movilidad y seguridad.","Salud, movilidad y economía.","Salud, seguridad y economía."], answer:1},
  {q: "74. ¿Cuáles son las ventajas de circular en ciclomotor?", choices:["Reducir la duración del trayecto.","Bajo precio y consumo.","Ambas respuestas son correctas."], answer:2},
  {q: "75. “La Educación Vial” en los programas escolares tiene como objetivo…", choices:["Que podamos circular libremente como queramos.","Velar por la seguridad y el comportamiento en las vías públicas, de forma responsable, y teniendo en cuenta a los otros usuarios de la vía.","Velar por la seguridad y el comportamiento en las vías públicas, de forma responsable, sin tener en cuenta a los otros usuarios de la vía."], answer:1},
  {q: "76. La movilidad eficiente busca:", choices:["Gastar más energía para recorrer menos distancia.","Minimizar el gasto energético y de recursos.","Usar vehículos más grandes."], answer:1},
  {q: "77. El peatón es especialmente vulnerable porque:", choices:["No tiene elementos de protección.","Siempre usa auriculares.","Conoce menos normas que los conductores."], answer:0},
  {q: "78. Uno de los errores más habituales de los peatones es:", choices:["Usar chalecos reflectantes.","No utilizar elementos reflectantes durante la noche.","Caminar por el lado izquierdo."], answer:1},
  {q: "79. La “Estrategia Española de Movilidad” entiende la movilidad como:", choices:["Un derecho y un elemento de cohesión social.","Una obligación laboral.","Un lujo de las grandes ciudades."], answer:0},
  {q: "80. ¿Qué significa reducir la “huella ecológica”?", choices:["Dejar de usar transporte.","Conducir de forma eficiente y cuidar el vehículo.","Aumentar la velocidad."], answer:1},
  {q: "81. Los Vehículos de Movilidad Personal (VMP) pueden alcanzar como máximo:", choices:["25 km/h.","40 km/h.","10 km/h."], answer:0},
  {q: "82. Los VMP tienen prohibido circular:", choices:["Por carriles bici.","Por aceras, autopistas y autovías.","Por calles urbanas."], answer:1},
  {q: "83. Un pasajero debe:", choices:["Mantener un ambiente tranquilo para no distraer al conductor.","Hablar fuerte para mantener despierto al conductor.","Manipular las puertas automáticas."], answer:0},
  {q: "84. En el autobús, los pasajeros deben conocer:", choices:["La localización del martillo de emergencia y del extintor.","Solo dónde se sientan.","Cómo abrir las ventanas delanteras."], answer:0},
  {q: "85. Usar la bicicleta como medio de transporte es beneficioso porque:", choices:["Aumenta el tráfico.","Es saludable, económico y sostenible.","Requiere mucha inversión."], answer:1},
  {q: "86. La Educación Vial contribuye a una sociedad:", choices:["Más segura y responsable.","Más competitiva.","Más dependiente del coche."], answer:0},
  {q: "87. ¿Qué busca principalmente la Educación Vial?", choices:["Enseñar a manejar vehículos","Promover actitudes seguras y responsables en la vía","Reducir el número de autos en circulación"], answer:1},
  {q: "88. ¿Qué aspecto combina la Educación Vial?", choices:["Normas, valores y comportamientos","Matemáticas y física","Tráfico y economía"], answer:0},
  {q: "89. ¿Por qué es importante la Educación Vial en la sociedad?", choices:["Porque contribuye a prevenir accidentes","Porque fomenta el uso del transporte privado","Porque enseña mecánica automotriz"], answer:0},
  {q: "90. ¿Cuál es un objetivo central de la Educación Vial?", choices:["Aumentar la velocidad promedio en las carreteras","Fomentar una convivencia segura en la vía","Disminuir el número de semáforos"], answer:1},
  {q: "91. ¿Cuándo comenzaron las primeras campañas de Educación Vial?", choices:["En el siglo XIX","A mediados del siglo XX","En el siglo XXI"], answer:1},
  {q: "92. ¿Qué factor impulsó la necesidad de la Educación Vial?", choices:["La invención del teléfono","El aumento del tráfico automotor","La reducción de accidentes"], answer:1},
  {q: "93. ¿Qué institución solía liderar las campañas viales en sus inicios?", choices:["Las autoridades de tránsito","Las empresas privadas","Las escuelas de arte"], answer:0},
  {q: "94. ¿Cómo se enseñaba la Educación Vial en sus primeros años?", choices:["Mediante charlas y carteles informativos","Con clases virtuales","Con simuladores de conducción"], answer:0},
  {q: "95. ¿Qué papel cumplen las nuevas tecnologías en la Educación Vial?", choices:["Facilitan el aprendizaje con recursos interactivos","Reemplazan la enseñanza presencial","Sustituyen las normas de tránsito"], answer:0},
  {q: "96. En 2022, ¿qué enfoque se fortaleció en la Educación Vial?", choices:["La seguridad y la responsabilidad compartida","El uso exclusivo del automóvil","La eliminación de señales de tránsito"], answer:0},
  {q: "97. ¿Qué grupo recibe especial atención en los programas actuales?", choices:["Niños y jóvenes","Solo conductores profesionales","Adultos mayores"], answer:0},
  {q: "98. ¿Qué recurso se usa hoy para fomentar la conciencia vial?", choices:["Campañas digitales y redes sociales","Periódicos en blanco y negro","Clases de historia"], answer:0},
  {q: "99. ¿Qué valor se promueve especialmente en la educación vial moderna?", choices:["Respeto","Competencia","Orgullo"], answer:0},
  {q: "100. ¿Qué relación tiene la Educación Vial con la movilidad sostenible?", choices:["Promueve modos de transporte seguros y ecológicos","Incentiva el uso del automóvil particular","Evita el uso del transporte público"], answer:0},
  {q: "101. ¿Qué medio de transporte sostenible requiere educación vial específica?", choices:["La bicicleta","El avión","El tren"], answer:0},
  {q: "102. ¿Qué objetivo persigue la movilidad sostenible?", choices:["Reducir el impacto ambiental y mejorar la convivencia vial","Aumentar la velocidad del tráfico","Incrementar el número de autos eléctricos"], answer:0},
  {q: "103. ¿Qué acción contribuye a la movilidad sostenible?", choices:["Caminar o usar transporte público","Usar autos grandes y potentes","Evitar compartir el vehículo"], answer:0},
  {q: "104. ¿Qué actitud fomenta la educación vial dentro de la movilidad sostenible?", choices:["Respeto por los demás y por el entorno","Competencia entre usuarios de la vía","Indiferencia ante las normas"], answer:0}
];

let current = 0;
const total = questions.length;
const userAnswers = new Array(total).fill(null);
const checked = new Array(total).fill(false);

const quizArea = document.getElementById('quizArea');
const prevBtn = document.getElementById('prevBtn');
const nextBtn = document.getElementById('nextBtn');
const restartBtn = document.getElementById('restartBtn');
const finishBtn = document.getElementById('finishBtn');
const feedback = document.getElementById('feedback');
const progressText = document.getElementById('progressText');
const progressFill = document.getElementById('progressFill');
const finalScore = document.getElementById('finalScore');

function renderQuestion(index){
  const item = questions[index];
  progressText.textContent = `Pregunta ${index+1} de ${total}`;
  const percent = Math.round(((index)/ (total-1)) * 100);
  progressFill.style.width = percent + '%';

  let html = '';
  html += '<div class="question">'+ item.q +'</div>';
  html += '<div class="choices">';
  item.choices.forEach((c, i) => {
    const checkedAttr = (userAnswers[index] === i) ? 'checked' : '';
    const disabled = checked[index] ? 'disabled' : '';
    html += `
      <label class="choice" data-choice="${i}">
        <input type="radio" name="choice" value="${i}" ${checkedAttr} ${disabled}>
        <span>${c}</span>
      </label>`;
  });
  html += '</div>';
  html += '<div class="meta" style="margin-top:6px;color:var(--muted)">Selecciona una opción para corregir automáticamente.</div>';
  quizArea.innerHTML = html;

  // attach change handlers to inputs for auto-correction
  document.querySelectorAll('input[name="choice"]').forEach(input => {
    input.addEventListener('change', (e) => {
      const val = Number(e.target.value);
      // store answer
      userAnswers[current] = val;
      // mark as checked and disable further changes for this question
      checked[current] = true;
      // disable all inputs for this question
      document.querySelectorAll('input[name="choice"]').forEach(inp => inp.disabled = true);
      // show immediate feedback
      showFeedbackFor(current);
    });
  });

  // Restore feedback if already answered
  if(checked[index]) {
    showFeedbackFor(index);
  } else {
    feedback.innerHTML = '';
  }

  prevBtn.style.display = (index===0)?'none':'inline-block';
  nextBtn.style.display = (index===total-1)?'none':'inline-block';
  finishBtn.classList.toggle('hide', index!==total-1);
}

function showFeedbackFor(index){
  const user = userAnswers[index];
  if(user === null){ feedback.innerHTML = '<span class="wrong">No ha seleccionado ninguna opción.</span>'; return; }
  const correct = questions[index].answer;
  if(user === correct){
    feedback.innerHTML = '<span class="correct">✓ Correcto</span><div class="answer-correct">Respuesta correcta: '+ questions[index].choices[correct] + '</div>';
  } else {
    feedback.innerHTML = '<span class="wrong">✗ Incorrecto</span><div class="answer-wrong">Respuesta correcta: '+ questions[index].choices[correct] + '</div>';
  }
}

prevBtn.addEventListener('click', ()=>{
  if(current>0){ current--; renderQuestion(current); }
});

nextBtn.addEventListener('click', ()=>{
  if(current < total-1){ current++; renderQuestion(current); }
});

restartBtn.addEventListener('click', ()=>{
  if(!confirm('¿Reiniciar el test? Se perderán las respuestas actuales.')) return;
  current = 0;
  for(let i=0;i<total;i++){ userAnswers[i]=null; checked[i]=false; }
  finalScore.classList.add('hide');
  feedback.innerHTML = '';
  renderQuestion(current);
});

finishBtn.addEventListener('click', finishTest);

function finishTest(){
  let correctCount = 0;
  for(let i=0;i<total;i++){
    if(userAnswers[i] === questions[i].answer) correctCount++;
  }
  const pct = Math.round((correctCount/total)*100);
  finalScore.classList.remove('hide');
  finalScore.innerHTML = `Resultado: <strong>${correctCount} / ${total}</strong> respuestas correctas — <strong>${pct}%</strong>`;
  window.scrollTo({top:document.body.scrollHeight, behavior:'smooth'});
  let unanswered = [];
  for(let i=0;i<total;i++) if(userAnswers[i] === null) unanswered.push(i+1);
  if(unanswered.length>0){
    finalScore.innerHTML += `<div style="margin-top:8px;color:var(--muted)">Preguntas sin responder: ${unanswered.join(', ')}</div>`;
  }
}

// inicializa
renderQuestion(current);

// atajos de teclado
document.addEventListener('keydown', (e)=>{
  if(e.key === 'ArrowRight') { if(current < total-1) { current++; renderQuestion(current); } }
  if(e.key === 'ArrowLeft') { if(current > 0) { current--; renderQuestion(current); } }
  if(e.key === 'Enter') { e.preventDefault(); }
});
</script>
</body>
</html>
