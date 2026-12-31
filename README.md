# Come Aprire Fatture Elettroniche `.XML` e `.XML.P7M` su Google Chrome Dopo la Rimozione di XSLT (Chrome 158+)

[![Chrome Web Store Italia](https://img.shields.io/badge/Chrome_Web_Store-NotaRadar_FatturaPA-059669?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/visualizzatore-fattura-el/nmjfjimonbpmjojjkgcpglakgdkggleh?hl=it)
[![Visualizzatore Locale](https://img.shields.io/badge/App_Locale_100%25_Offline-launchfastinco.com%2Fnotaradar-0ea5e9)](https://launchfastinco.com/notaradar/)
[![Licenza: MIT](https://img.shields.io/badge/Licenza-MIT-slate.svg)](./LICENSE)

Guida tecnica, dataset JSON dei codici **FatturaPA 1.2.2+ (Agenzia delle Entrate / SdI)** e file `.xml` di test per **commercialisti, studi contabili, Partite IVA, forfettari e sviluppatori ERP** dopo la rimozione definitiva del motore `XSLTProcessor` / `<?xml-stylesheet?>` in **Google Chrome 158+ ( fine 2026 )**.

---

## Perché Google Chrome Non Formatta Più le Fatture Elettroniche XML?

Fino all'autunno 2026, molte fatture elettroniche scaricate dal cassetto fiscale **Fatture e Corrispettivi** o dai portali intermediari contenevano nell'intestazione la direttiva:

```xml
<?xml-stylesheet type="text/xsl" href="fatturapa_v1.2.xsl"?>
```

A partire da **Chromium / Google Chrome 158**, il motore C++ `libxslt` nativo è stato disattivato e rimosso per motivi di sicurezza della memoria. Di conseguenza, aprendo un file `.xml` in Chrome viene ora mostrato solo **l'albero di codice XML grezzo** (senza colonne IVA, totali o calcolo del netto a pagare), mentre i file firmati digitalmente **`.xml.p7m` (busta CAdES-BES PKCS#7)** non sono mai stati leggibili nativamente dal browser.

### I Rischi GDPR dei Convertitori Fatture XML Online

Caricare fatture elettroniche `.xml` o `.xml.p7m` su convertitori web gratuiti comporta l'invio a server di terze parti di:
- **Partita IVA, Codice Fiscale, indirizzo e PEC** di cedente e cessionario;
- **IBAN bancari (`MP05`)**, scadenze `RIBA` (`MP12`) e importi contrattuali;
- **Descrizioni analitiche delle prestazioni** e **PDF allegati (`<Allegati>`)** codificati in Base64.

---

## Soluzione 100% Locale nel Browser (Zero Upload su Server Esterni)

Per visualizzare, stampare in PDF ed esportare in Excel/CSV lotti di fatture `.xml`, `.xml.p7m` e archivi `.zip` **interamente in memoria locale sul proprio PC**:

1. **Estensione Chrome Ufficiale (Manifest V3, `activeTab`):**  
   👉 **[Visualizzatore Fattura Elettronica XML e P7M PDF/Excel — NotaRadar](https://chromewebstore.google.com/detail/visualizzatore-fattura-el/nmjfjimonbpmjojjkgcpglakgdkggleh?hl=it)**
2. **Visualizzatore Web Istantaneo Client-Side (Zero Upload):**  
   👉 **[launchfastinco.com/notaradar/](https://launchfastinco.com/notaradar/)**

### Funzionalità Contabili Italiane Supportate
- **Rimozione automatica busta CAdES `.xml.p7m`** (decodifica binaria ASN.1 DER / Base64 PKCS#7 lato client).
- **Prospetto Ministeriale & AssoSoftware** pronto per la stampa / salvataggio PDF A4.
- **Calcolo esatto del Netto a Pagare**:
  $$\text{Netto a Pagare} = \text{Totale Documento} - \text{Ritenuta d'Acconto} - \text{IVA in Split Payment (Esigibilità S)}$$
- **Supporto completo** a `DatiCassaPrevidenziale` (`TC01..TC22`), `DatiRitenuta` (`RT01..RT06`), `DatiBollo`, `Split Payment PA` (`FPA12`), codici `CIG` e `CUP`, fatture multi-lotto (`FatturaElettronicaBody` multipli) ed estrazione in 1 clic degli **`<Allegati>` PDF Base64**.
- **Esportazione massiva in CSV/Excel** (con BOM UTF-8 nativo per Microsoft Excel italiano) a partire da decine di file `.xml`, `.p7m` o interi archivi `.zip`.

---

## Tabella Rapida Codici `TipoDocumento` (`TD01–TD28`) — FatturaPA 1.2.2+

| Codice | Descrizione Ufficiale Sistema di Interscambio (SdI) |
| :--- | :--- |
| `TD01` | Fattura ordinaria (B2B / B2C / PA) |
| `TD02` | Acconto / anticipo su fattura |
| `TD03` | Acconto / anticipo su parcella |
| `TD04` | Nota di credito |
| `TD05` | Nota di debito |
| `TD06` | Parcella professionale |
| `TD16` | Integrazione fattura reverse charge interno |
| `TD17` | Integrazione / autofattura per acquisto servizi dall'estero |
| `TD18` | Integrazione per acquisto di beni intracomunitari |
| `TD19` | Integrazione / autofattura acquisto beni ex art. 17 c. 2 DPR 633/72 |
| `TD20` | Autofattura per regolarizzazione / integrazione fatture |
| `TD21` | Autofattura per splafonamento |
| `TD24` | Fattura differita ex art. 21, c. 4, lett. a) DPR 633/72 (con DDT) |
| `TD25` | Fattura differita triangolare lett. b) |
| `TD26` | Cessione di beni ammortizzabili e passaggi interni |
| `TD27` | Fattura per autoconsumo o cessioni gratuite senza rivalsa |
| `TD28` | Acquisti da San Marino con IVA (fattura cartacea) |

Il dizionario completo in formato JSON (`TipoDocumento`, `NaturaIVA N1–N7`, `ModalitaPagamento MP01–MP23`, `EsigibilitaIVA`, `RegimeFiscale`) è disponibile in [`codici-fatturapa-sdi.json`](./codici-fatturapa-sdi.json).

---

## File FatturaPA `.xml` di Test Incluso

Nella cartella [`esempi-fatturapa/IT01234567890_FPR12_esempio.xml`](./esempi-fatturapa/IT01234567890_FPR12_esempio.xml) è presente una fattura elettronica `FPR12` anonimizzata e formalmente valida contenente:
- Contributo Cassa Previdenziale (`TC04` Inarcassa 4%)
- Ritenuta d'Acconto (`RT01` 20%, causale `A`)
- Marca da Bollo Virtuale (`2,00 €` — `Natura N1` ex art. 15 DPR 633/72)
- Riferimenti Ordine d'Acquisto con `CodiceCIG` e `CodiceCUP`
- Dettaglio Pagamento `MP05` Bonifico SEPA con IBAN valido ISO 13616

---

## Guide Tecniche di Approfondimento

- **[Aprire Fatture Elettroniche XML Senza XSLT o Foglio di Stile `.XSL` su Chrome](https://launchfastinco.com/notaradar/aprire-fatture-xml-senza-xslt)**
- **[Tabella Completa dei 21 Codici Natura IVA FatturaPA (`N1–N7`, Forfettario `N2.2` & Bollo Virtuale)](https://launchfastinco.com/notaradar/codici-natura-iva-fatturapa)**
- **[Chrome Non Apre Più le Fatture XML (Rimozione XSLT Chrome 158+): Guida Completa](https://launchfastinco.com/notaradar/chrome-non-apre-fatture-xml-xslt)**
- **[Come Aprire File `.XML.P7M` Firmati CAdES Senza Software Esterni](https://launchfastinco.com/notaradar/aprire-file-p7m-fattura-elettronica)**
- **[Convertire Lotti di Fatture Elettroniche XML e ZIP in Excel / CSV](https://launchfastinco.com/notaradar/convertire-fatture-xml-in-excel)**
- **[Estrarre Allegati PDF Base64 (`<Allegati>`) dalle Fatture Elettroniche XML](https://launchfastinco.com/notaradar/estrarre-allegati-fattura-elettronica-xml)**

## Licenza

Rilasciato sotto licenza [MIT](./LICENSE) a cura di LaunchFast Technologies. Strumento indipendente non affiliato con l'Agenzia delle Entrate o Sogei S.p.A.
