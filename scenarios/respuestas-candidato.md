# Respuestas del Candidato — Harold Correa
# Track: AWS

## 1. API pasa readiness pero falla liveness bajo picos

primero revisaría los logs con `kubectl logs -p` y los eventos del pod con
`kubectl describe pod` para confirmar que efectivamente es la liveness la que
lo está matando y no otra cosa

mi hipótesis es que `periodSeconds: 3` es demasiado agresivo — cuando la app está 
bajo carga no alcanza a responder `/live` a tiempo y K8s la mata
pensando que está colgada cuando en realidad solo está ocupada

lo cambiaría a 15s y subiría el `failureThreshold` a 3, así tiene margen real
antes de reiniciarse. también revisaría si los limits de CPU están causando
throttling porque eso también lentifica todo


## 2. HPA escala pods pero latencia sigue alta y CPU baja

hipótesis 1 sería que la DB es el cuello de botella: si RDS está saturada o el
connection pool está agotado, meter más pods no sirve de nada porque todos
se quedan esperando respuesta de la base de datos

la hipótesis 2 es que el HPA está escalando por la métrica equivocada:CPU no sirve
si la app pasa la mayor parte del tiempo esperando I/O, en ese caso la métrica
útil sería latencia p95 o profundidad de la cola

puede ser eso o que hay un límite de concurrencia hardcodeado en la app: si cada
pod solo puede manejar N conexiones simultáneas y ese N está mal configurado,
más pods no cambia nada


## 3. Arquitectura mínima para RPO=5min y RTO=30min

para el RPO: RDS con `backup_retention_period = 7` y Multi-AZ activado — la
réplica es síncrona y el failover es automático, la pérdida de datos debería
ser de segundos

para el RTO: según la documentación el failover de Multi-AZ tarda 1-2 minutos,
el resto lo consume que la app detecte la caída y reconecte — para que eso
funcione necesita usar el endpoint de RDS y tener retry logic. dicho esto,
no lo he probado en un incidente real así que lo validaría con un simulacro
antes de confiar en ese número

Point-in-Time Recovery de RDS cubre el RPO con granularidad de 1 minuto

el trade-off es que Multi-AZ duplica el costo — si el presupuesto no alcanza
la alternativa es backups automáticos y asumir un RTO mayor


## 4. Riesgo real de imagen :latest en producción

el problema concreto es que si un deploy falla y necesito hacer rollback,
`:latest` puede haber cambiado — no tengo garantía de que volver al tag
anterior me dé exactamente lo que tenía antes

también puede pasar que dos nodos del mismo cluster tengan versiones distintas
de la imagen si la jalaron en momentos diferentes, y en una fintech no poder
auditar qué código exacto estaba corriendo en producción es un problema serio

la solución es simple: tags fijos tipo `payments-api:1.4.2-abc1234`


## 5. Pipeline de 25 minutos con bypass de tests

si el equipo está haciendo bypass es porque el pipeline duele más de lo que
ayuda, el problema pienso que es el diseño no la disciplina

lo que yo haría: paralelizar lint, unit tests y build para que corran al mismo
tiempo en lugar de uno tras otro — eso solo ya baja bastante el tiempo. los
tests lentos (integración, e2e) los movería a que corran solo en merge a main,
no en cada PR. caché de dependencias con `actions/cache` para no reinstalar
todo desde cero en cada run

y guardrails que no se puedan saltear: branch protection en main con CI
obligatorio, el terraform apply solo puede correr desde main



## 6. Diferencia operativa entre blue/green y canary para API de pagos

blue/green: tienes dos ambientes, switcheas el 100% del tráfico de golpe —
el rollback es instantáneo pero si hay un bug le llega a todos al mismo tiempo

canary: la nueva versión arranca recibiendo solo el 5-10% del tráfico, si
las métricas están bien vas subiendo de a poco — un bug solo afecta ese
porcentaje mientras lo detectas

para pagos yo usaría canary en cualquier cambio que toque lógica de
autorización o cobros, el daño es controlable. blue/green para cambios de
infra donde quiero simplicidad operativa


## 7. Evitar que secretos queden en logs de pipeline

lo más básico: usar GitHub Secrets en lugar de variables de entorno planas,
GitHub los enmascara automáticamente en los logs. nunca hacer `echo` de un
secreto en ningún step

más importante aún: la imagen no debería tener secretos, se inyectan en
runtime via Kubernetes Secrets o AWS Secrets Manager — si el secreto no está
en el pipeline no puede filtrarse ahí

y como capa de detección: `truffleHog` como step antes del build, si
encuentra algo el pipeline falla antes de llegar a producción



## 8. OOMKilled cada 2 horas pero el nodo muestra memoria libre

esto pasa porque el OOM killer no mira la memoria del nodo sino la del
contenedor — si el pod tiene `limits.memory: 256Mi` y la app llega a 257Mi,
K8s lo mata aunque el nodo tenga 8GB libres

el patrón de cada 2 horas me hace pensar en un memory leak: la app va
acumulando memoria poco a poco hasta tocar el límite, se reinicia, y vuelve
a empezar

para confirmarlo:
```bash
kubectl describe pod <nombre> | grep -A5 "OOMKilled"
kubectl top pod <nombre> --containers
```

corto plazo subo el límite para ganar tiempo, mientras busco el leak en el
código — lo más común es conexiones que no se cierran o caches sin TTL


## 9. Diferencia práctica entre ulimit, cgroups y requests/limits en K8s

siendo honesto, ulimit y cgroups los conozco de nombre pero no los he
tocado en producción. lo que sí uso son los requests/limits de K8s,
`requests` para que el scheduler sepa dónde meter el pod y `limits`
como techo — si supera memoria OOMKill, si supera CPU se frena pero
no muere. que K8s usa cgroups por debajo lo leí pero no lo he
configurado directamente


## 10. Síntomas de agotar file descriptors y cómo mitigarlo

nunca he tenido este problema en producción así que voy por lo que
conozco de teoría: el error típico sería `too many open files` en
los logs y conexiones que empiezan a fallar sin razón aparente

lo que haría es revisar cuántos file descriptors tiene abiertos el
proceso, y si el problema es recurrente lo más probable es que haya
conexiones que no se están cerrando en el código. no tengo experiencia
directa con esto


## 11. Métrica y alerta para degradación silenciosa de un worker de colas

el problema con un worker es que K8s puede verlo como "vivo" pero
internamente dejó de procesar — las probes no detectan eso

lo que yo monitorearía es la profundidad de la cola, si el worker está
funcionando la cola se vacía, si empieza a acumularse hay algo mal

algo así:
```yaml
alert: WorkerQueueDepthCreciendo
expr: queue_depth > 1000 and deriv(queue_depth[5m]) > 0
for: 10m
```

en pagos esto importa especialmente porque el risk-worker parado significa
que las transacciones se están procesando sin pasar por scoring de fraude

## 12. Correlacionar un incidente entre logs, trazas y métricas

la idea que tengo es que el `trace_id` es lo que une todo — si está
en los logs y en las trazas puedes saltar de una métrica anómala en
Grafana directamente al request que falló

en la práctica no he correlacionado logs y trazas en producción
todavía, lo he visto en demos de OpenTelemetry pero no es algo que
haya implementado yo mismo