---
title: QtUsb — Verifica della scrittura bulk OUT parziale
component: QtUsb
status: needs-review
source:
  - src/usb/qusbendpoint.cpp
last_reviewed: 2026-12-19
---

# QtUsb — Verifica della scrittura bulk OUT parziale

**Prova da eseguire.** In `cb_out()`, dopo una scrittura parziale riuscita,
`mid(sent)` conserva i byte ancora da inviare. Prima `mid(0, total - sent)`
conservava l'inizio del buffer e poteva duplicare dati già inviati.

## Prova mirata

- [ ] Preparare 2.000 byte in dieci blocchi da 200 byte distinguibili, da A a J.
- [ ] Simulare nella callback `LIBUSB_TRANSFER_COMPLETED` con `length = 2000`
      e `actual_length = 200`. Verificare che il nuovo invio contenga esattamente
      i 1.800 byte da B a J e che non sia ancora emesso `bytesWritten`.
- [ ] Completare i 1.800 byte residui. Verificare che `bytesToWrite()` sia zero
      e che i dati ricevuti coincidano con l'originale, senza omissioni o duplicati.
- [ ] Ripetere con un unico completamento da 2.000 byte. Verificare che non parta un secondo invio.

La suddivisione interna in pacchetti USB può produrre una sola callback finale.
Una stampa lunga da sola non dimostra che il ramo parziale sia stato eseguito.

## Prova con Cashier

- [ ] Compilare QtUsb separatamente e verificare che Cashier carichi la libreria
      aggiornata e usi il percorso QtUsb. Su Windows il percorso nativo USBPRINT
      non esegue `cb_out()`.
- [ ] Inviare due etichette diverse consecutive. Verificare che ciascuna esca
      una sola volta, completa e in ordine. Se richiesto durante la prima scrittura,
      `OnLine` deve arrivare dopo lo svuotamento del buffer.

Annotare piattaforma, libreria caricata, stampante, valori di `length` e
`actual_length` ed esito delle due prove separatamente.
