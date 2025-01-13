# Architettura server

## Principi Generali
* **Un servizio => una stack**, questo per gestire in modo resiliente gli spazi. Il servizio di ingress della stack (tipicamente l'api) avrà anche il network esterno di appartenenza del broker in modo da consentire agli altri servizi i vederlo e di potervi interagire
