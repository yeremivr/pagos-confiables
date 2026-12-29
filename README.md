# El pago que nunca existió

**Confianza digital** · **Pagos** · [Accesos](https://github.com/yeremivr/accesos-confiables) · [Cifrado](https://github.com/yeremivr/cifrado-confiable)

Un cliente muestra su celular, el comercio recibe la alerta de «pago confirmado» y entrega el producto. Todo parece normal, salvo por un detalle: nadie pagó.

Para lograrlo no haría falta tocar el saldo de nadie. Bastaría con que alguien dentro del sistema pudiera **publicar un aviso falso**.

Este caso de estudio diseña la seguridad de PagoFácil, una billetera digital ficticia, y sigue el recorrido de un pago QR para responder una pregunta: **¿quién tiene permiso de decir que un pago ocurrió?**

## La arquitectura

![Arquitectura propuesta de la billetera, desde la app hasta los aliados externos](diagramas/arquitectura.png)

Solo el Motor de Pagos puede modificar saldos y solo él puede anunciar un pago confirmado. Los demás servicios verifican la firma del aviso antes de creerle.

## Tres riesgos con el mismo número

La matriz les dio 6 puntos a tres riesgos. El número no alcanzaba para decidir, así que comparamos otra cosa: si el daño se puede deshacer.

| Orden | Riesgo | ¿Se puede revertir? |
|:--:|---|---|
| 1 | Aviso de pago falso | No: el producto ya se entregó |
| 2 | Cambio de saldos desde otro servicio | Comparte la causa del primero |
| 3 | Cobro doble por un reintento | Sí, con conciliación y devolución |

Los dos primeros nacen del mismo punto: la identidad y la clave de firma del Motor. Por eso proponemos una sola intervención para ambos.

## Lo que proponemos

- **La clave de firma no sale de su bóveda.** El Motor pide firmar; nunca recibe la clave.
- **Un solo emisor autorizado.** El bus rechaza un pago confirmado que venga de otra identidad.
- **Desconfianza en ambos extremos.** Quien recibe el aviso comprueba la firma, la antigüedad y que no sea repetido.
- **Límite por operación.** Si algo falla, el daño tiene un tope.

También evaluamos que cada comercio consultara al Motor antes de entregar. Es más simple, pero carga al sistema en las horas pico, así que la dejamos como medida temporal para montos altos.

## El recorrido completo

![Recorrido de un pago QR, desde la solicitud hasta la liquidación](diagramas/recorrido-pago-qr.png)

## ¿Y si mañana se agrega un asistente de IA?

Lo tratamos como a cualquier otro servicio, con una regla más estricta: nunca recibe permiso para modificar saldos. Consulta solo lo que el usuario ya puede ver, y toda acción necesita la confirmación de una persona.

## Referencias usadas

OWASP API Security Top 10 (2023), NIST SP 800-207 sobre Zero Trust, NIST SP 800-61 sobre respuesta a incidentes, OWASP Top 10 for LLM Applications (2025) y la Resolución SBS 504-2021.

## Límites

Es un diseño, no un sistema en funcionamiento. Ningún control se ha probado todavía, y los diagramas señalan cuáles siguen como propuesta. Esperamos que la intervención baje el riesgo de 6 a 3, pero eso solo será cierto cuando una prueba rechace un aviso falso.

## Queda una pregunta abierta

Todo este diseño descansa en una idea: nadie más puede hacerse pasar por el Motor de Pagos. ¿Y si quien lo intenta ya está dentro de la red?

Llevamos esa pregunta a otro escenario, un banco completo, en **[Accesos confiables](https://github.com/yeremivr/accesos-confiables)**. Revisamos su diseño varias veces y parecía correcto. No lo era.

## El trabajo completo

El [informe completo](docs/informe.pdf) reúne la matriz de riesgos, la revisión con OWASP API Security Top 10, el plan de monitoreo y a sus autores.

UPC, 2026. Se usaron asistentes de IA como apoyo.
