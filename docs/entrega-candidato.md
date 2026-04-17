# Entrega

## 1. Modalidad y alcance

- Track: AWS (EKS + RDS PostgreSQL + GitHub Actions)
- Supuestos que manejé:
  - ambiente de dev/staging con idea de llevarlo a prod
  - equipo chico de 1-2 personas, no puedo proponer cosas que nadie va a poder mantener
  - presupuesto limitado
  - cumplimiento basico tipo PCI-DSS

## 2. Estrategia de arquitectura

NovaLedger tiene 4 servicios sobre EKS:

- payments-api — la mas critica, publica, tiene que estar siempre arriba
- risk-worker — consume una cola, si se atrasa hay que saberlo
- reconciliation-job — batch nocturno, si falla hay que enterarse
- ops-portal — interno, menos critico

lo que propongo:
- namespace dedicado `novaledger` con label `compliance: pci`
- RDS Multi-AZ para cumplir RPO 5min y RTO 30min
- subnets privadas sin salida directa a internet
- security groups separados por capa
- HPA en payments-api para los picos de 250 TPS

lo que no resolvi y lo reconozco:
- EKS en una sola AZ, sin multi-AZ en nodos no hay HA real
- no hay WAF ni rate limiting en el ingress
- los pods pueden comunicarse entre si sin restriccion, faltan network policies

## 3. Estrategia CI/CD

lo que cambié y por qué:

- quité el `permissions: write-all` — darle permisos totales al pipeline no tiene sentido
- separé el `terraform plan` del `terraform apply` — asi alguien revisa que va a cambiar 
antes de que se aplique solo
- agregué `environment: production` para que haya aprobacion humana antes del apply
- el pipeline solo corre desde `main`
- al final del deploy meto `kubectl rollout status` para que falle si el pod no levanta

lo que dejé pendiente: el apply sigue en el pipeline porque el equipo es chico y necesita 
velocidad, en el futuro se podria migrar a GitOps con ArgoCD

## 4. Observabilidad

Métricas:
- cambié scrape_interval de 1s a 15s — con 1s el sistema de monitoreo se muere solo
- subi la retencion a 15 dias — 2 dias no alcanza si el incidente se descubre el lunes
- la alerta mas importante que agregaria es queue_depth del risk-worker

Trazas:
- OTEL Collector recibe trazas por gRPC y las manda a Tempo
- lo clave es que el trace_id viaje entre servicios para correlacionar errores
- lo que no toqué: el TLS esta desactivado en el exportador, no lo cambié porque no queria 
romper algo sin entender bien como configurar los certificados

Logs:
- quité el `LOG_LEVEL: debug` del worker, en prod eso expone datos y genera ruido

## 5. Mantenibilidad

- Terraform separado en modulos: network, compute, data
- variables de secretos sin valor por defecto, Terraform te obliga a pasarlos
- tags en todos los recursos
- Kustomize para diferencias entre ambientes sin duplicar archivos

## 6. Operaciones automatizadas

lo que ya tenía el repo y tiene sentido:
- `preflight.sh` verifica dependencias antes de operar
- `slo_check.py` valida error rate y latencia antes de un deploy
- Makefile como punto de entrada unico

rollback basico:
```bash
kubectl rollout history deployment/payments-api -n novaledger
kubectl rollout undo deployment/payments-api -n novaledger
kubectl rollout status deployment/payments-api -n novaledger
```

## 7. Rollback y respuesta a incidentes

Kubernetes: `kubectl rollout undo` revierte en menos de 60 segundos, pero solo funciona 
bien con tags fijos, con `:latest` el rollback puede traer de vuelta la misma imagen rota

Terraform: el tfstate guarda el estado anterior, el `terraform plan` antes del apply es la
primera defensa contra cambios destructivos

Base de datos: con backup_retention=7 y Point-in-Time Recovery de RDS se puede restaurar 
con granularidad de 5 minutos, eso cubre el RPO

si llega un incidente:
1. ver que alerta disparó en Grafana
2. si fue un deploy reciente, rollback inmediato
3. buscar el trace_id en los logs para ver donde falló
4. corregir y redesplegar, o restaurar desde backup
5. documentar para no repetirlo

## 8. Riesgos que encontré

Password hardcodeado en Terraform y K8s: 
no tiene logica poner una contraseña en el codigo, cualquiera con acceso al repo tiene acceso a la DB de pagos — corregido

DB abierta a 0.0.0.0/0: 
el security group permitía conexiones desde cualquier IP del mundo, para una DB financiera eso no tiene defensa — corregido

terraform apply sin plan ni aprobacion: 
el pipeline aplicaba cambios sin que nadie revisara, un error ahi puede bajar prod — corregido

imagen :latest en prod:
sin tag fijo no hay rollback confiable — corregido

backup_retention = 0: 
fintech sin backups de la DB de pagos — corregido

scrape_interval 1s: 
Prometheus scrapeando cada segundo puede tumbar el propio monitoreo — corregido

replicas: 1:
cualquier restart deja la API sin disponibilidad — corregido

deletion_protection = false: 
la DB se podia borrar con un terraform destroy — corregido

permissions: write-all: 
permisos totales sin necesidad — corregido

subnet privada enrutando por IGW: 
la red que se llama privada tenia la misma salida a internet que la publica, basicamente era publica tambien — corregido

## 9. Lo que quedó sin resolver

-EKS en una sola AZ: si us-east-1a falla, todo cae
-TLS desactivado en OTEL: no lo toqué porque no quería romper la config sin entender bien los certificados
-sin network policies: los pods hablan entre sí libremente
-sin WAF en el Ingress: payments-api pública sin proteccion L7

## 10. Plan 30/60/90 dias

primeros 30 dias:
- migrar secretos a AWS Secrets Manager con rotacion automatica
- activar Multi-AZ en RDS
- branch protection en GitHub con CI obligatorio
- alertas basicas en Grafana con runbook por alerta

dias 31-60:
- network policies default-deny en K8s
- TLS en comunicaciones internas
- WAF basico en el Ingress
- EKS en multiples AZs
- pipeline en menos de 5 minutos

dias 61-90:
- evaluar ArgoCD para separar CI del deploy
- canary deployments para payments-api
- SLOs formales con error budgets
- runbooks automatizados para incidentes frecuentes
- revision de costos y rightsizing