# Datenübertragung per Mqtt

Das Internet der Dinge verschickt in unserem Fall seine Daten per Mqtt. Dabei handelt es sich um ein Content-basiertes Protokoll, d.h. man muss vorher wissen, was einem entgegen kommt, damit man es verarbeiten kann.

## Verbindungsaufbau
Wir kommunizieren über einen öffentlichen Broker von [HiveMQ](https://www.hivemq.com). 