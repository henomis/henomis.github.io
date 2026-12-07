---
date: '2026-12-07T08:00:00+01:00'
title: 'mcpfold: code mode per MCP, come libreria Go e come comando'
tags: ["go", "ai", "mcp", "open-source", "mcpfold"]
showToc: true
TocOpen: false
draft: false
hidemeta: false
comments: false
disableHLJS: true
disableShare: false
hideSummary: false
searchHidden: true
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
featuredImage: "/images/mcpfold001.jpg"
images: ["/images/mcpfold001.jpg"]
code:
  maxShownLines: -1
cover:
    image: "/images/mcpfold001.jpg"
    alt: "mcpfold: code mode per MCP"
    caption: ""
    relative: false
    hidden: false
---

Dai a un modello qualche server MCP e si ritrova con decine di tool. Lo schema di ogni tool sta nel suo contesto prima ancora che faccia qualcosa. Poi ogni passo è una chiamata a un tool e il suo risultato, e la chiamata successiva con il suo risultato si impila sopra. Con tanti tool e tanti passi il contesto continua a crescere, e ogni token costa.

mcpfold è la mia risposta. Porta il code mode in MCP: il modello scrive un breve script, lo script chiama i tool in una sandbox, e torna indietro solo il valore finale. Ho fatto un breve video che lo spiega, e il resto di questo articolo segue lo stesso percorso.

{{< youtube wul0-T_3ObQ >}}

## Cos'è il code mode

Nel normale MCP il ciclo è il modello. Chiama un tool, legge tutto il risultato, decide, e chiama il successivo. Ogni risultato intermedio passa dal suo contesto, anche quando gli serve un solo campo per fare la chiamata dopo.

Con il code mode il ciclo lo scrive il modello. Sa scrivere codice, quindi scrive uno script che chiama i tool come funzioni e passa un risultato alla chiamata successiva:

```js
const orders = tools.list_orders({ status: "late" });
const ids = orders.map((o) => o.customer);
const people = tools.get_customers({ ids });
return people.map((p) => p.email);
```

Gli ordini e i clienti non arrivano mai al modello. Arriva solo la lista delle email. Il contesto resta piccolo, qualunque sia il numero di tool e di chiamate che lo script fa.

## Due tool: search ed execute

mcpfold serve un'intera API di tool attraverso due tool MCP.

`search` trova i tool per parola chiave. Restituisce dichiarazioni TypeScript invece di schemi JSON, perché sono più corte e un modello le legge facilmente:

```ts
/** Get the weather. */
"get-weather"(input: {
  /** city name */ city: string;
  units?: string
}): { temp: number };
```

Con `detail: "names"` elenca ogni tool in una riga, così il modello vede prima tutto il catalogo e poi chiede le dichiarazioni che gli servono.

`execute` esegue il JavaScript. Il codice è il corpo di una funzione: le chiamate ai tool sono sincrone, un tool che fallisce lancia un errore che lo script può catturare, e `return` restituisce il valore. Torna indietro anche l'output di `console.log`, come log.

## La sandbox

Lo script è codice scritto da un modello, quindi gira in una sandbox. Ha solo l'oggetto `tools` e la console: niente file, niente rete, niente timer, niente variabili d'ambiente. Ogni esecuzione ha anche dei limiti. Di default sono 30 secondi, 100 chiamate ai tool, 64 KiB di output e 64 MiB di memoria, e puoi cambiarli tutti.

Ci sono due backend:

- **QuickJS** gira su WebAssembly con wazero, senza cgo. Ogni esecuzione ha un'istanza nuova con un tetto di memoria. Usalo per codice di cui non ti fidi, che è il caso normale.
- **goja** è puro Go e più leggero, ma non ha un limite di memoria. Usalo per codice di cui ti fidi.

## La libreria Go

In modalità server aggiungi le tue funzioni Go. mcpfold costruisce i loro schemi dai tipi Go, e le descrizioni dai tag `jsonschema` delle struct:

```go
type addInput struct {
    A float64 `json:"a" jsonschema:"first number"`
    B float64 `json:"b" jsonschema:"second number"`
}

s := mcpfold.New(&mcp.Implementation{Name: "demo", Version: "0.1.0"}, quickjs.New())
s.Add(mcpfold.NewTool("add", "Add two numbers.",
    func(_ context.Context, in addInput) (float64, error) { return in.A + in.B, nil }))
s.Run(ctx, &mcp.StdioTransport{})
```

In modalità proxy metti mcpfold davanti a un server MCP che hai già. `AddUpstream` legge i suoi tool una volta e li registra con un prefisso, così i tool di server diversi non si scontrano:

```go
s := mcpfold.New(impl, quickjs.New())
s.AddUpstream(ctx, cs, "files_")
s.Run(ctx, &mcp.StdioTransport{})
```

Il server è costruito sul [Go SDK ufficiale di MCP](https://github.com/modelcontextprotocol/go-sdk), quindi tutto ciò che fa girare l'SDK, lo fa girare anche mcpfold.

## Il comando mcpfold

La modalità proxy è quella che serve alla maggior parte delle persone, e non dovrebbe richiedere di scrivere Go. Per questo mcpfold esiste anche come comando. Gli passi il comando che avvia il tuo server MCP, poi aggiungi mcpfold al tuo client al posto di quel server:

```bash
mcpfold npx -y @modelcontextprotocol/server-everything
```

Per più server, ogni flag `-upstream` ne aggiunge uno, con il suo prefisso. Un upstream può essere un comando locale via stdio, un server remoto via streamable HTTP, o un URL SSE. I client raggiungono mcpfold via stdio o via HTTP:

```bash
mcpfold -upstream 'fs_=npx -y @modelcontextprotocol/server-filesystem /tmp' \
        -upstream 'gh_=https://example.com/mcp' -header 'Authorization: Bearer TOKEN' \
        -transport http -addr :8080
```

Altri flag scelgono la sandbox, i limiti e il livello di log. Le istruzioni che mcpfold manda ai client elencano ogni upstream con il suo nome e il suo prefisso, così il modello distingue i server.

## Provalo

Scarica il comando per Linux, macOS o Windows dalle [release](https://github.com/henomis/mcpfold/releases), installalo con Go, oppure fallo girare in Docker:

```bash
go install github.com/henomis/mcpfold/cmd/mcpfold@latest
docker run -i --rm mcpfold -upstream https://example.com/mcp
```

L'immagine Docker va prima costruita dal repository, con `docker build -t mcpfold .`.

Aggiungi `mcpfold npx -y @modelcontextprotocol/server-everything` al tuo client MCP come server stdio, e chiedi:

```text
Echo back "hello from code mode", then add up the numbers
from 1 to 10 using only the tool that sums two numbers, one pair at a time.
Tell me the echo and the total.
```

Il modello dovrebbe trovare i tool da solo e fare le nove addizioni in un unico script, così le somme parziali non passano mai dal suo contesto. La risposta è il messaggio ripetuto e un totale di 55.

## Open source, e ancora giovane

mcpfold è open source con licenza Apache 2.0, e l'API può ancora cambiare. Tutto parte da [simonevellei.com/mcpfold](https://simonevellei.com/mcpfold), con la guida, e il codice e gli esempi sono nel [repository](https://github.com/henomis/mcpfold). Se lo metti davanti ai tuoi server, raccontami in una issue cosa ha funzionato e cosa ti ha messo in difficoltà.

Più tool ha un modello, più MCP costa. mcpfold lascia che il modello scriva il ciclo in codice, così nel suo contesto arriva solo la risposta, per i tuoi tool Go o davanti a qualunque server MCP.
