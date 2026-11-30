# Escenarios de prueba — ampliación de AASP

**Estado general: NO EJECUTADO.** Este documento constituye un diseño de pruebas, no evidencia de aprobación ni de fallo.  
**Alcance:** [casos de uso de ampliación](../01_requisitos/casos-uso-ampliacion.md) y [requisitos ampliados](../01_requisitos/requisitos-ampliacion.md).  
**Herramientas recomendadas:** Cypress E2E/API; Vitest para lógica de negocio; ESLint y `yarn types` para controles estáticos.

## Matriz de escenarios propuestos

| Caso de prueba | CU / RF | Tipo | Datos y pasos esenciales | Resultado esperado | Estado |
| --- | --- | --- | --- | --- | --- |
| CP-AUT-01 | CU-AUT-01 / RF-AUT-01 | Positivo | Usuario de prueba vigente; iniciar sesión con credenciales válidas | Sesión iniciada, usuario correcto y acceso permitido | No ejecutado |
| CP-AUT-02 | CU-AUT-01 / RF-AUT-01 | Negativo | Contraseña errónea; intentar entrar a una ruta privada | Error genérico, sin sesión ni datos privados | No ejecutado |
| CP-AUT-05 | CU-AUT-01 / RF-AUT-01 | Negativo | Enviar el formulario con usuario o contraseña vacíos | Envío impedido por validación; no se crea sesión ni se accede a recursos privados | No ejecutado |
| CP-AUT-03 | CU-AUT-02 / RF-AUT-02 | Positivo | Registrar identificador libre con datos válidos | Usuario único persistido y habilitado para acceso | No ejecutado |
| CP-AUT-04 | CU-AUT-02 / RF-AUT-02 | Negativo | Repetir nombre de usuario o confirmar contraseña distinta | Registro rechazado; no hay cuentas parciales o duplicadas | No ejecutado |
| CP-AUT-06 | CU-AUT-02 / RF-AUT-02 | Negativo | Forzar un error de persistencia al confirmar un registro válido | Registro informado como fallido; no existe cuenta parcial y el identificador queda libre | No ejecutado |
| CP-TX-15 | CU-TX-01 / RF-TX-01 | Positivo | Pago a receptor existente con monto positivo y modalidad de pago válida | Transacción completada; saldos actualizados exactamente una vez y notificación de pago generada | No ejecutado |
| CP-TX-16 | CU-TX-01 / RF-TX-01 | Negativo | Pago dirigido a un receptor inexistente | Transacción no creada; saldos sin cambios y sin notificación | No ejecutado |
| CP-TX-17 | CU-TX-01 / RF-TX-01 | Negativo | Monto cero, negativo o no numérico; confirmar el pago | Validación rechaza el envío; no se crea transacción ni cambian los saldos | No ejecutado |
| CP-TX-18 | CU-TX-02 / RF-TX-02 | Positivo | Solicitud de pago a receptor válido con monto y descripción | Solicitud registrada como pendiente; receptor notificado y saldos sin cambios | No ejecutado |
| CP-TX-19 | CU-TX-02 / RF-TX-02 | Negativo | Solicitud dirigida a un receptor inexistente | No se crea la solicitud ni se genera notificación; saldos sin cambios | No ejecutado |
| CP-TX-20 | CU-TX-02 / RF-TX-02 | Negativo | Monto cero, negativo o no numérico en una solicitud | Validación rechaza el envío; sin solicitud creada ni notificación | No ejecutado |
| CP-TX-21 | CU-TX-03 / RF-TX-04 | Positivo | El receptor abre una solicitud pendiente dirigida a él y acepta | Débito al receptor y crédito al solicitante una sola vez; estado final y notificación generada | No ejecutado |
| CP-TX-22 | CU-TX-03 / RF-TX-06 | Negativo | Intentar aceptar o rechazar una solicitud ya resuelta | Operación rechazada; saldos sin cambios y sin efectos ni notificaciones duplicadas | No ejecutado |
| CP-TX-23 | CU-TX-03 / RF-TX-08 | Negativo | Actor no autorizado, ni solicitante ni receptor, intenta resolver la solicitud | Operación rechazada en servidor; la solicitud sigue pendiente y sin efectos financieros | No ejecutado |
| CP-TX-09 | CU-TX-04 / RF-TX-09 | Positivo | Usuario con varios movimientos personales; consultar y paginar | Datos propios, importes y estados correctos, sin duplicados | No ejecutado |
| CP-TX-10 | CU-TX-04 / RF-TX-09 | Negativo | Consultar historial sin sesión o intentar acceder a datos privados de otro usuario | Acceso denegado; no hay filtración de transacciones | No ejecutado |
| CP-TX-13 | CU-TX-04 / RF-TX-09 | Negativo | Simular una consulta fallida del historial de movimientos | Se informa el error sin mostrar datos ajenos; los saldos no cambian | No ejecutado |
| CP-TX-11 | CU-TX-05 / RF-TX-10 | Positivo | Abrir detalle de transacción visible al actor | Se muestran participantes, importe, descripción y estado | No ejecutado |
| CP-TX-12 | CU-TX-05 / RF-TX-10 | Negativo | Solicitar detalle privado ajeno o identificador inexistente | Respuesta de denegación o no encontrado, sin datos privados | No ejecutado |
| CP-TX-14 | CU-TX-05 / RF-TX-10 | Negativo | Abrir la URL del detalle con sesión inválida o vencida | Se exige iniciar sesión; no se muestran datos de la transacción | No ejecutado |
| CP-CTA-01 | CU-CTA-01 / RF-CTA-01 | Positivo | Asociar cuenta de prueba válida y luego deshabilitarla | Asociada al titular; deshabilitación reflejada sin afectar otras cuentas | No ejecutado |
| CP-CTA-02 | CU-CTA-01 / RF-CTA-01 | Negativo | Número de cuenta inválido o intentar alterar cuenta ajena | Validación o denegación; no hay modificación ilegítima | No ejecutado |
| CP-CTA-03 | CU-CTA-01 / RF-CTA-01 | Negativo | Simular fallo al asociar o deshabilitar una cuenta de prueba | Operación informada como fallida; se conserva el estado anterior de las cuentas | No ejecutado |
| CP-CON-01 | CU-CON-01 / RF-CON-01 | Positivo | Buscar usuario existente y añadirlo a contactos | Resultado permitido; relación propia creada una sola vez | No ejecutado; alta por verificar |
| CP-CON-02 | CU-CON-01 / RF-CON-01 | Negativo | Agregar contacto duplicado, inexistente o de otro usuario | No duplicados, filtración ni asociación ajena | No ejecutado; alta por verificar |
| CP-CON-03 | CU-CON-01 / RF-CON-01 | Negativo | Simular error de persistencia al agregar un contacto | Se conserva la lista previa; sin duplicados ni asociaciones parciales | No ejecutado; alta por verificar |
| CP-GAS-01 | CU-GAS-01 / RF-GAS-01 | Positivo | Dividir 10.00 entre 3 participantes según política definida | Participaciones de 3.34, 3.33 y 3.33; suma 10.00; solicitudes pendientes; sin movimientos de saldo | No ejecutado; nueva funcionalidad |
| CP-GAS-02 | CU-GAS-01 / RF-GAS-01 | Negativo | Duplicar participante, introducir importe inválido o reintentar tras error | Rechazo o reintento seguro; sin solicitudes parciales ni duplicadas | No ejecutado; nueva funcionalidad |
| CP-GAS-03 | CU-GAS-01 / RF-GAS-01 | Negativo | Reparto personalizado cuya suma no coincide con el total | Se impide la confirmación y no se crean solicitudes | No ejecutado; nueva funcionalidad |
| CP-NOT-01 | CU-NOT-01 / RF-NOT-01 | Positivo | Generar solicitud y abrir bandeja del destinatario | Aparece una notificación correspondiente; sin duplicados | No ejecutado |
| CP-NOT-02 | CU-NOT-01 / RF-NOT-01 | Negativo | Abrir notificación ajena o reintentar resolución inválida | No se muestra evento ajeno ni se genera notificación financiera duplicada | No ejecutado |
| CP-NOT-03 | CU-NOT-01 / RF-NOT-01 | Negativo | Abrir la bandeja de notificaciones sin sesión válida o con sesión expirada | Acceso denegado; no se exponen notificaciones ni eventos de terceros | No ejecutado |

**Nota:** CP-GAS-01 usa tres participantes como receptores de las solicitudes; la inclusión del organizador requiere una decisión de producto. Los valores en centavos son un criterio de diseño, no comportamiento observado.

## Defectos reservados vinculados

| Defecto | Riesgo cubierto | Pruebas relacionadas |
| --- | --- | --- |
| DF-001 | Rechazar una solicitud altera saldos | Casos de la línea base CU-TX-03; ampliar regresión |
| DF-002 | Resolución repetida causa débitos/créditos o eventos duplicados | CU-TX-03, CP-NOT-02 |
| DF-003 | Pérdida de precisión monetaria | RF-TX-07, CP-GAS-01 (futura) |
| DF-004 | Autorización insuficiente | CP-TX-10, CP-TX-12, CP-CTA-02 |

Fuente: [registro de defectos reservados](../03_mantenimiento/defectos-reservados.md). No se declara ninguno reproducido mediante estas especificaciones.

## Evidencia mínima por ejecución

Por cada prueba registrar: identificador, requisito/CU, commit y entorno, datos iniciales, actor, pasos, resultado esperado, resultado observado, estado (**Aprobado**, **Fallido**, **Bloqueado** o **No ejecutado**), evidencia y defecto asociado si procede. Una prueba negativa se marca **Aprobada** cuando el sistema rechaza correctamente una operación inválida.

## Archivos heredados para reutilizar, previa revisión

- `cypress/tests/ui/auth.spec.ts`: inicio de sesión y registro.
- `cypress/tests/ui/transaction-feeds.spec.ts`: feeds e historial.
- `cypress/tests/ui/transaction-view.spec.ts`: detalle.
- `cypress/tests/ui/bankaccounts.spec.ts`: cuentas de prueba.
- `cypress/tests/ui/new-transaction.spec.ts`: búsqueda de usuarios en transacciones.
- `cypress/tests/ui/notifications.spec.ts`: notificaciones.

No se han añadido ni ejecutado pruebas automatizadas con este cambio documental. Los comportamientos no implementados deben registrarse como **Bloqueados** al planificar su ejecución, no como fallos confirmados.
