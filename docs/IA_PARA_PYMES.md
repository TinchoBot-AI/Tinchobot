# IA para pymes en tres ejercicios

[Practicar en la web](https://tinchobot.com/ia-para-pymes?utm_source=github&utm_medium=referral&utm_campaign=primera_tarea) · [Descargar las tres fichas en PDF](https://github.com/TinchoBot-AI/Tinchobot/raw/main/docs/ia-para-pymes.pdf) · [Ver TinchoBot en acción](https://tinchobot.com/?utm_source=github&utm_medium=referral&utm_campaign=primera_tarea#videos) · [Ver la serie en YouTube](https://www.youtube.com/playlist?list=PLKKRnPqLs7yQ)

Empezá por una tarea que hacés seguido. Copiá un bloque completo en un chat de IA autorizado o resolvelo con tu equipo en papel. Abrí el resultado al final y compará. **Todos los datos son ficticios.** Podés hacer la prueba sin una cuenta de TinchoBot. No pegues información de clientes ni archivos internos.

## Ventas

[Copiá el ejemplo de ventas desde la web](https://tinchobot.com/ia-para-pymes?utm_source=github&utm_medium=referral&utm_campaign=primera_tarea#ventas)

**¿Qué presupuestos siguen abiertos?** Identificá las ventas pendientes y el próximo paso para cada cliente.

```text
P14 · Taller Sur pidió una llamada el 9 de abril. Sigue abierto.
P15 · Río Azul aceptó el presupuesto. La venta está cerrada.
P16 · Casa Olmo espera el costo del envío. Sigue abierto.

Mostrame solo los presupuestos abiertos. Para cada uno indicá el número, el cliente, el estado y un próximo paso sugerido. Usá solo estos datos. No inventes fechas ni contactes a nadie.
```

<details>
<summary>Ver el resultado esperado y cómo revisarlo</summary>

| Presupuesto | Estado | Próximo paso sugerido |
| --- | --- | --- |
| P14 · Taller Sur | Espera una llamada | Llamar el 9 de abril |
| P16 · Casa Olmo | Espera el costo de envío | Calcular el envío |

Deben quedar solo P14 y P16. P15 ya se cerró y el 9 de abril corresponde únicamente a Taller Sur. Antes de llamar, confirmá la fecha con tu equipo.

</details>

[Cómo definir un pedido · 52 s](https://www.youtube.com/watch?v=sxONtLX28T4)

## Reuniones

[Copiá el ejemplo de reuniones desde la web](https://tinchobot.com/ia-para-pymes?utm_source=github&utm_medium=referral&utm_campaign=primera_tarea#reuniones)

**¿Quién hace qué después de la reunión?** Convertí un acta en una lista de tareas y detectá qué falta acordar.

```text
En la reunión del 6 de mayo, Paz acordó revisar el stock el 7 de mayo.
Luis va a preparar la propuesta. Quedó pendiente definir la fecha.
También hay que cotizar el flete. Nadie asumió esa tarea.

A partir de esta acta, armá una tabla con tarea, responsable y fecha. Si falta un dato, escribí «Por definir». Respetá lo que se acordó. No asignes tareas ni envíes mensajes.
```

<details>
<summary>Ver el resultado esperado y cómo revisarlo</summary>

| Tarea | Responsable | Fecha |
| --- | --- | --- |
| Revisar el stock | Paz | 7 de mayo |
| Preparar la propuesta | Luis | Por definir |
| Cotizar el flete | Por definir | Por definir |

El 6 de mayo es la fecha de la reunión. Solo la revisión de stock tiene fecha acordada. Confirmá con el equipo quién cotiza el flete y los dos plazos pendientes.

</details>

[Qué modo de reunión elegir · 52 s](https://www.youtube.com/watch?v=Qp90cklxwWw)

## Compras

[Copiá el ejemplo de compras desde la web](https://tinchobot.com/ia-para-pymes?utm_source=github&utm_medium=referral&utm_campaign=primera_tarea#compras)

**¿Qué precio falta confirmar?** Encontrá diferencias entre dos listas antes de preparar una cotización.

```text
Dos listas del 12 de junio, sin aprobación. Precios por unidad en euros.
Lista A · Caja chica 8 € y caja grande 12 €.
Lista B · Caja chica 8 € y caja grande 15 €.

Compará cada producto. Mostrá ambos precios, la diferencia absoluta y si coinciden. Marcá las diferencias para revisar. No decidas qué lista está vigente. No cambies ni envíes precios.
```

<details>
<summary>Ver el resultado esperado y cómo revisarlo</summary>

| Producto | Lista A | Lista B | Diferencia | Resultado |
| --- | --- | --- | --- | --- |
| Caja chica | 8 € | 8 € | 0 € | Coinciden |
| Caja grande | 12 € | 15 € | 3 € | Revisar |

La diferencia de 3 € es de la caja grande. Que dos cifras coincidan tampoco garantiza su vigencia. Pedí la lista aprobada antes de cotizar.

</details>

[Cómo revisa un pedido el equipo de IA · 52 s](https://www.youtube.com/watch?v=nraoVyFgb_A)

### Taller para equipos

[Descargá la ficha de una página](https://github.com/TinchoBot-AI/Tinchobot/raw/main/docs/taller-ia-para-pymes.pdf) para trabajar este caso en 25 minutos. Una persona compara las dos tarifas a mano y otra revisa lo que propone la IA. Al final, acuerden quién debería confirmar la lista vigente y cuánto tiempo les llevó verificar la respuesta.

## ¿Te conviene repetir la prueba?

Compará dos casos de dificultad parecida. Medí cuánto tardás con tu método habitual y cuánto con IA **incluyendo la revisión**. Anotá omisiones y datos inventados. Si faltó un control, corregí el pedido y volvé a probar antes de aplicarlo a tu negocio.

| Tarea | Minutos sin IA | Minutos con IA y revisión | Errores que corregiste | Quién aprueba |
| --- | --- | --- | --- | --- |
| Tu ejemplo | | | | |

[Coordiná una demo para tu pyme](mailto:martin@thxu.eu?subject=TinchoBot%20-%20Mi%20primera%20tarea) · [Proponé un caso público con datos ficticios](https://github.com/TinchoBot-AI/Tinchobot/issues/new?template=caso-de-uso.md) · [Volver a TinchoBot](../README.md)
