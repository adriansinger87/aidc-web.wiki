# Datenübertragung per MQTT

Das Internet der Dinge verschickt in unserem Fall seine Daten per `Message Queuing Telemetry Transport`, kurz MQTT. Dabei handelt es sich um ein Content-basiertes Protokoll, d.h. man muss vorher wissen, was einem entgegen kommt, damit man es verarbeiten kann. Wenn das Datenformat nicht stimmt, dann bemerkt man den Fehler erst zur Laufzeit des Programms, also Daumen drücken! 👍 

## Der Verbindungsaufbau
Wir kommunizieren über einen öffentlichen Broker von [HiveMQ](https://www.hivemq.com). Zum Verbindungsaufbau braucht man:
* die Adresse des Brokers: `broker.hivemq.com`
* einen Port oder Websocket, in unserem Fall `8000`
* eine Client-ID, die individuell festgelegt werden kann.

## Das Datenformat
