# big_data — Pipeline Real Time (GCP)

Pipeline de datos **en tiempo real** sobre Google Cloud para la evaluación de Big Data (DUOC).
Ingesta continua desde la API DUOC, streaming a BigQuery y dashboards en vivo en Looker Studio.

```
API DUOC  --POST-->  Cloud Run  --publica-->  Pub/Sub  --stream-->  Dataflow  --insert-->  RegistrosRT
   (1)                  (2)                     (3)                    (4)                   (RAW, crece solo)
                                                                                              │
                                                          v_ventas_live (LIMPIA al vuelo) ◄───┘
                                                                                              │
                                                                                  Looker (2 dashboards)
```

Todo el montaje está automatizado en la carpeta [`setup_rt/`](setup_rt/). Ver
[`setup_rt/LEEME.md`](setup_rt/LEEME.md) para la guía completa.

## Arranque rápido (Cloud Shell)
```bash
cd ~
rm -rf big_data
git clone https://github.com/catalinalagosgomez/big_data.git
cd big_data/setup_rt
bash setup_todo.sh
```

## Recursos que crea
| Recurso | Nombre |
|---|---|
| Tópico / Suscripción Pub/Sub | `transacciones` / `transacciones-sub` |
| Webhook (Cloud Run) | `webhookingesta` |
| Job de Dataflow | `cargaStreamBQ` |
| Dataset BigQuery | `DatosTiempoReal` |
| Tabla RAW | `RegistrosRT` |
| Capa limpia | `ventas_clean` |
| Vista en vivo (Looker) | `v_ventas_live` |

> La parte GCP se hace en una sola sesión del lab. **Acuérdate de detener el job de Dataflow** al terminar para no gastar créditos.
