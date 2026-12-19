# TWINCAP — FINANCIAL DOMAIN FREEZE (FREEZE FORMAL DEL DOMINIO FINANCIERO)

> **El dominio financiero está congelado. UX/UI puede modificar la forma en que las reglas se presentan, pero no las reglas mismas.**
>
> Documento de estado del freeze formal autorizado por la auditoría externa y el fundador el 2026-09-13.
> Fuente normativa maestra: `docs/PROJECT-RULES.md`. Prompt de la etapa: `docs/freeze + UX-UI.md`.

---

## 1. Fecha del freeze

**2026-09-13** — decisión del fundador tras la aprobación de la auditoría externa sobre los resultados de R15.3.2.

## 2. Versión / ronda que lo origina

- **R15.3** (2026-09-11): cierre de integridad referencial y veredicto §33-H `FINANCIAL DOMAIN FROZEN` (suite 1340/1340 + índices materializados en Atlas).
- **R15.3.1** (2026-09-12): hardening sin cambios de modelos; veredicto §26-L `READY FOR FINANCIAL FREEZE`.
- **R15.3.2** (2026-09-13): cierre definitivo de concurrencia financiera, serialización de saldos (18/18) y consolidación de reglas; veredicto §49: base lista para el cierre final.
- **Auditoría externa (2026-09-13):** aprobó los resultados de R15.3.2 y autorizó el freeze formal del dominio financiero.

## 3. Alcance congelado

El dominio financiero de TwinCap queda FROZEN a partir de R15.3.2 en `master`:

- Reglas financieras (semántica, modelo monetario, cálculos)
- Fuente de verdad de saldos
- Modelo monetario (minor units, sin floats)
- Semántica de saldos negativos
- Reglas de transferencias y multimoneda
- Garantías de atomicidad y concurrencia
- CAS, idempotencia, mecanismos de serialización
- Semántica de movimientos e integridad referencial
- Garantías de multi-tenancy

## 4. Reglas financieras congeladas

Fuente maestra: `docs/PROJECT-RULES.md` (§3–§13, §16). Resumen:

1. **Transferencia interna ≠ ingreso ni gasto** — mover dinero entre cuentas propias no cambia el resultado económico.
2. **Saldo de cuenta ≠ resultado económico** — el flujo de dinero y el resultado financiero son cosas distintas.
3. **Crédito recibido ≠ compra a crédito** — financiamiento es deuda; bien a crédito es `Payable`; el total de un `Payable` nunca se recontabiliza como gasto al registrar pagos.
4. **Venta ≠ cobro necesariamente** — venta a crédito genera cuenta por cobrar sin entrada de dinero.
5. Métricas del dashboard derivan del `kind`/naturaleza de cada movimiento — jamás sumar ciegamente por `type`.
6. **Fechas financieras = fechas civiles** — instante temporal ≠ fecha de negocio; prohibido compensar con offsets ±1 día sin causa raíz; conversión explícita respecto a timezone.
7. **Crédito otorgado: el abono amortiza primero el capital, solo el interés es ingreso** — `creditGrantedAbono` (no económico) recupera capital; `creditGrantedAbonoInterest` (ingreso) es el excedente; `creditGrantedWriteOff` registra gasto por el capital no recuperado sin volver a reducir el saldo de la cuenta (el dinero salió al otorgar el crédito); el pago inicial de venta POS a crédito reusa `creditGrantedAbono` con context Business y SÍ es ingreso (context-aware).

## 5. Operaciones cubiertas

Matriz completa de cuenta(s) afectada(s): `docs/PROJECT-RULES.md` §8.1 (mínimo obligatorio). Incluye:

- createMovement / updateMovement (amount y account A→B) / deleteMovement
- createTransfer / updateTransfer (source, destination, ambos) / deleteTransfer
- createSale / deleteSale
- createAbono / editAbono / deleteAbono / editPrincipal
- deleteCreditReceived / deleteCreditGranted / deletePayable / writeOff
- setInitialBalance (opening)
- Cualquier operación nueva DEBE añadirse a la matriz antes de existir.

## 6. Garantías de atomicidad

- Toda operación multi-documento financiera usa transacciones MongoDB reales (`uow.withTransaction` + misma session en todos los repos) — `docs/PROJECT-RULES.md` §7.
- Operaciones single-document usan operaciones atómicas de documento.
- Pregunta de atomicidad: ¿puede la operación quedar parcialmente aplicada?
- Tokens one-time (reset/verify email): consume + update en la MISMA transacción (R15.3.2 §26); hash fuera de la tx.
- Verificación empírica: suite de transacciones 120/120 (12 archivos) + `auth-atomicity` 2/2 con rollback real + 3 tests de rollback REAL en R14.

## 7. Garantías de concurrencia

- **Regla fundamental (R15.3.2):** toda operación que pueda modificar directa o indirectamente el saldo de una cuenta debe participar en el mecanismo de serialización de TODAS las cuentas afectadas.
- Método: `touch()` de la cuenta (bump `__v`) DENTRO de la misma transacción que escribe los movements; `touchAccounts` (dedupe por Set + ejecución secuencial) como ÚLTIMA escritura en los 11 use cases que mueven dinero (`touch-accounts.ts:33-38`).
- Prohibido `Promise.all`/`Promise.allSettled` sobre queries que compartan `ClientSession` (MongoServerError 251 / hangs).
- Write-skew sobre saldos derivados: pares concurrentes A–F (N=10–25) que reconcilian el ledger final (`concurrency-write-skew-pairs.test.ts`, 15/15).
- Matriz de serialización cerrada 18/18 filas FAIL → OK (`docs/R15.3.2-matrix.md`).

## 8. CAS (Optimistic Concurrency)

- Documentos con CAS: Movement (`__v`), Transfer (version), agregados financieros (CreditReceived, CreditGranted, Payable — `credit.version`), Account (touch).
- Versión: `doc.__v ?? 0` o campo `version` explícito.
- Escritura: `runVersionedUpdate` (filtro `__v: expectedVersion` + `$inc`).
- Conflicto → `ConflictError`; la garantía vive en el filtro atómico de Mongo, no en el cliente.
- Dedupe: si una operación toca dos cuentas iguales, el touch/bump NO se dispara dos veces.

## 9. Idempotencia

- Creaciones financieras con `idempotencyKey` OBLIGATORIA: createMovement, createTransfer, createSale, createCreditReceived, createCreditGranted, createPayable, setInitialBalance (y definidas como idempotentes en actions).
- Claim atómico: índice unique `(userId, action, key)` + TTL 24h deterministas; E11000 → `duplicateRequest`.
- Gate `committed`: la key jamás se libera post-commit (R15.3.1 P1.2).
- Deletes: idempotentes por naturaleza (segundo intento → NotFoundError); sin key por diseño.
- Retry nunca produce duplicación.

## 10. Multimoneda

- Moneda de origen/destino independientes; `amount` origen/destino independientes.
- Tasa: `deriveExchangeRate()` (sourceMajor/destinationMajor, exponentes ISO 4217); `effectiveExchangeRate` siempre derivado; la UI NUNCA pide tasa manual.
- NO convertir monedas en la UI — agrupar por moneda de forma honesta.
- Abono desde cuenta de moneda distinta a la deuda → rechazado.
- Prohibido asumir moneda silenciosamente (`?? 'COP'`, `|| 'COP'`, fallback) — la UI resuelve la moneda real o muestra estado inconsistente/error (R15.3.2 F5).

## 11. Saldos negativos

- Estado permitido (política F5): el sistema NO bloquea la intención del usuario por fondos insuficientes.
- `InsufficientFundsWarning` estructurado + confirmación del saldo negativo (saldo actual/operación/proyectado).
- La UI muestra saldo negativo en rojo. Semántica: realidad financiera registrada, no sistema roto.

## 12. Integridad referencial

- Movimientos del sistema usan `link` (kind + refId) — referencias a padres vivos.
- Lectura: `filterMovementsWithLiveParents` (fail-closed — padre inexistente ⇒ excluido del saldo).
- Invariante permanente: `saldo = suma de movimientos válidos`. Ninguna operación nueva puede crear caminos que rompan esta propiedad.

## 13. Fuente de verdad de saldos

- Definición única: `computeAccountLiveBalance` + `MovementRepository.findByAccountIdForBalance(tx?)`.
- `aggregateBalance` ELIMINADO del código — NO reintroducir (cualquier reintroducción es regresión).
- Saldo derivado de la suma de movimientos válidos (supervivientes de `filterMovementsWithLiveParents`).
- Agregaciones monetarias: núcleo único `sumSafeMinorUnits()`; prohibido `reduce((s,x) => s + x.amount.amount, 0)`.

## 14. Opening balances

- Una sola apertura por cuenta: guard `countOpeningMovements` + `ConflictError` + índice único parcial `link.kind=opening` en movements + atomicidad.
- `setInitialBalance` corre dentro de `uow.withTransaction`.
- El backstop MongoDB impide doble opening incluso bajo carrera (verificado en E2E duplicate-opening).

## 15. Multi-tenancy

- Aislamiento por `workspaceId`; el usuario accede vía su `Membership`.
- Toda query DEBE filtrar por `workspaceId`; falta de filtro = defecto.
- Recursos inexistentes o ajenos → `NotFoundError` — jamás exponer datos de otro tenant.
- Verificado: `tenant-touch.test.ts` (workspace boundary con tx real) + 38 tests de aislamiento.

## 16. Reconciliación

- `findOrphanMovements` + `runReconcileDiagnosis` (honesto: nunca finge reparar).
- Clasificación: manual / unknown-kind / reconciled / orphan / ambiguous.
- Unknown y ambiguous se EXCLUYEN del saldo (fail-closed).
- `isModernRecord` (cutoff 2026-09-09): agregados modernos sin movement → `ConflictError`; legacy → warn+continue.

## 17. Índices de producción relevantes

Materializados y verificados en Atlas (`autoIndex` desactivado en producción desde R15.2-C1; la materialización/verificación es vía `scripts/ensure-*.mjs --apply` / `scripts/verify-*.mjs` o el workflow manual `.github/workflows/index-ops.yml` con secret `MONGODB_URI_ATLAS`; el CI normal NUNCA toca Atlas):

- **movements**: opening único parcial `{workspaceId, accountId}` filtered `link.kind=opening` + índices de balance/filtro.
- **idempotency**: unique `{userId, action, key}` + TTL 24h.
- **dashboard** y **monitor**: índices de agregación/rate-limit (`key_1` único + TTL).
- **authtokens**: compound `{userId, purpose, createdAt}` + partial unique `{userId, purpose}` filtered `used:false` (1 token activo) + TTL `expiresAt_1`.

## 18. CONTRACT OK 5/5 (2026-09-13)

Verificación final contra Atlas: **CONTRACT OK 5/5** — dashboard, monitor, movement, idempotency, auth-token. Comando: `pnpm indexes:verify` (orquesta `scripts/verify-all-indexes.mjs`; fail-closed). Los 3 índices de auth-token ya estaban materializados con propiedades exactas antes de desactivar `autoIndex` (verificación `--apply` fue no-op).

## 18-bis. Excepciones activas al freeze (registro oficial)

Cada excepción ES SUSTRACCIONES-CERO y solo se materializa con la Fase D de la ronda; cualquier desvío del alcance aquí descrito REQUIERE nueva aprobación del fundador.

### EXC-2 (2026-10-19, DOM-1 de la ronda final pre-beta) — Edición de venta y términos de crédito

| Campo                      | Contenido                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Origen                     | Feedback de usuarios beta + solicitud del fundador (2026-10-19): "No pude editar una venta o su deuda asociada. Acepté un pago menor al registrado en la venta y la app no maneja ese caso. Un usuario debería poder editar número de cuotas, valor de las cuotas, y sobre todo editar el total"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Aprobación                 | **EXPLÍCITA del fundador (2026-10-19)**: "aprobado" al plan completo incluyendo el alcance de DOM-1 (ver `docs/odd/tasks/beta-feedback-round.md`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Procedimiento §20          | Pasos 1-6 completados en la auditoría del 2026-10-19 (la venta es la única entidad financiera sin edición — delete-only; el gap es real de corrección de datos/integridad; corrección mínima = editar solo PRECIOS por línea + cascada estricta); paso 7 cubierto por la aprobación del plan                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Qué regla del dominio toca | (1) `Sale` no exponía camino de edición (create/add-abono/delete únicamente); (2) `EditPrincipalInput` de créditos otorgados congelaba `installments`/`installmentValue`/`frequency` (solo el capital era editable, CRED-G-5)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Alcance mínimo aprobado    | (1) `updateSale`: edita SOLO los precios unitarios por línea (ítems/cantidades/snapshots de costo NO editables en v1 — la reversa de consumo de inventario queda fuera); recalcula subtotal/total con los guards existentes (`assertSafeMinorUnits`, precio > 0); (2) cascada en transacción con CAS en ambos agregados: venta de contado → movimiento `salePayment` actualizado (conserva su categoría de usuario, re-fetch como updateMovement) + touch de cuenta; venta on-credit → nuevo `principal` del crédito vinculado según el modelo (NEW R5-D0b: `principal = nuevo total` — el crédito dueña la deuda completa y el pago inicial ya es su abono #1, NO se descuenta dos veces; LEGACY: `principal = nuevo total − upfront`) con guard `nuevo principal ≥ Σ abonos`; **RCA 2026-10-19 con repro real contra Mongo: los créditos sale-born NO tienen movimiento `creditGrantedPrincipal` por diseño (create-sale R5-D0b) — su ausencia es legítima y la cascada de `updateSale` solo actualiza el agregado crédito** (el espejo del movimiento queda como defensa para datos standalone-style); (3) créditos written-off y ventas borradas: bloqueados; (4) `editPrincipal` RECHAZA créditos sale-born (`SALE_BORN_CREDIT_EDIT_MSG` → `error.saleBornCreditEdit` — el capital de una venta se corrige desde la VENTA; mismo precedente que `SALE_BORN_CREDIT_DELETE_MSG`) y acepta `installments`/`installmentValue`/`frequency` OPCIONALES para standalone (patch: ausente = sin cambio; validaciones espejo del create R5-D1) — campos INFORMATIVOS que jamás tocan movimientos ni resultado económico; (5) el monto ya cobrado NUNCA puede quedar por encima del nuevo total (guard `newTotal ≥ Σ abonos` / `newPrincipal ≥ Σ abonos`); (6) "Required movement not found for modern record" mapea a `error.ledgerIntegrity` (mensaje honesto, no el genérico de duplicado) |
| Prohibiciones intactas     | NO editar cantidades ni items de la venta (inventario); NO tocar `Money`/kinds/semántica económica (el resultado se recalcula solo por la corrección del monto, nunca por reclasificación); NO editar ventas borradas ni créditos castigados; NO backfill de datos                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Verificación               | Tests unitarios de `updateSale` (contado, on-credit NEW/LEGACY, guards de incobrable/borrado/CAS) + términos de `editPrincipal` + suites enfocadas + suite completa reglamentaria de cierre de la ronda                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

### EXC-1 (2026-09-30, Fase D de la ronda final pre-beta) — Contexto Personal/Negocio en créditos

| Campo                      | Contenido                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Origen                     | Nueva solicitud de producto del fundador (2026-09-30): "Los créditos y cuentas por cobrar deben poder establecerse como Personal o Negocio"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Aprobación                 | **EXPLÍCITA del fundador (2026-09-30)**: "Autorizo, pero debes documentarlo correctamente" — tras presentar el análisis de viabilidad de las 9 solicitudes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Procedimiento §20          | Pasos 1-6 completados en la auditoría previa (hallazgo documentado en la tabla de análisis de viabilidad de la ronda; impacto determinado; corrección mínima propuesta); paso 7 cubierto por esta autorización                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Qué regla del dominio toca | Comportamiento contextual fijo de los movimientos derivados de créditos: `create-credit-granted.ts:103` y `create-credit-received.ts:102` hardcodean `context: 'Personal'` y `CreateCreditReceivedInput` / `CreateCreditGrantedInput` no exponen el campo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Alcance mínimo aprobado    | (1) Campo opcional `context?: MovementContext` en ambos DTOs de creación de créditos; (2) el use case valida el valor (isMovementContext) y hace default `"Personal"` — la semántica legacy queda preservada byte a byte para los registros existentes; (3) NO se persiste campo nuevo en los modelos de credit (el context vive en el MOVIMIENTO derivado, única fuente, misma doctrina payables); (4) write-path de payables ya admite context (`create-payable.ts:79`, `input.context`) — solo se expone en la UI + el action lee el campo; (5) las acciones derivadas (abonos, edit/delete, recepciones) propagan el contexto del agregado padre en TODOS los movimientos derivados, como ya hace `edit-abono.ts:344`; (6) los documentos EXISTENTES no se re-etiquetan — sin backfill de datos |
| Prohibiciones intactas     | NO reintroducir `Account.scope` (D3-bis R4); NO tocar `Money`/saldos/kinds/semántica económica; NO reclasificar movimientos legacy en masa                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Precedente normativo       | El mismo patrón (campo `context` en agregado + herencia en movimientos derivados) fue aprobado por el fundador en la Ronda Producto 1 para Payables                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Verificación               | La Fase D incluye suites enfocadas de credits + payables + aislamiento tenant, y la suite completa reglamentaria de cierre de la ronda                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

## 19. Relación entre dominio financiero y UX/UI

- **UX/UI DEBE ADAPTARSE AL DOMINIO. EL DOMINIO NO DEBE ADAPTARSE A UX/UI.**
- UX/UI puede modificar la forma en que las reglas se presentan (jerarquía, cards, microcopy, navegación, estados), pero NO las reglas mismas.
- Prohibido recalcular saldos financieramente en frontend, duplicar reglas en componentes o crear una segunda fuente de verdad. Frontend presenta; backend/domain calcula y garantiza.
- La UI DEBE hacer visible la robustez existente del dominio (confianza): saldos negativos claros, transferencias entre monedas con ambas cantidades, estados explícitos, mensajes precisos.
- Regresión financiera prohibida: después de cada conjunto significativo de cambios UX se verifica que sigan funcionando crear/editar/eliminar movimientos, transferencias, multimoneda, saldo negativo, créditos, abonos, POS, opening balances, multi-cuenta, idempotencia y aislamiento tenant.

## 20. Procedimiento excepcional para reabrir el freeze

Si durante UX/UI aparece evidencia de un defecto financiero REAL:

1. **Detener** la modificación.
2. **Documentar** el hallazgo.
3. Indicar exactamente qué regla del dominio afecta.
4. Explicar por qué constituye un defecto real.
5. Determinar impacto.
6. Proponer la corrección mínima necesaria.
7. **Solicitar aprobación explícita** antes de modificar el dominio congelado.

NO se permite romper el freeze por: preferencias estéticas, comodidad del frontend, simplificación de componentes, reducción de código, cambios de nombres, preferencias personales del agente, similitud con un competidor, "me parece más intuitivo", o deseos de implementar funcionalidad nueva.

---

## Conclusión

TwinCap tiene, desde R15.3.2 (2026-09-13), un **dominio financiero congelado**: reglas, fuente de verdad, atomicidad, concurrencia, CAS, idempotencia, multimoneda, saldos negativos, integridad referencial, opening balances, multi-tenancy y reconciliación verificados empíricamente y documentados. La etapa UX/UI construye sobre esta base estable.

> **"El dominio financiero está congelado. UX/UI puede modificar la forma en que las reglas se presentan, pero no las reglas mismas."**
