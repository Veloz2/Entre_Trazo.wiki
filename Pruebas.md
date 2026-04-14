# Pruebas

## Pruebas manuales
| Caso | Resultado esperado |
|---|---|
| Formulario válido | Solicitud guardada, emails enviados |
| Email inválido | Error visible, no se guarda |
| Fecha pasada | Campo bloqueado |
| Sin login | Redirige al login |
| Login incorrecto | Error, sin acceso |
| Cambio de estado | Actualizado en BD |

## Pruebas automatizadas
./mvnw test