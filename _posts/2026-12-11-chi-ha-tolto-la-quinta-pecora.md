---
title: "Chi ha tolto la quinta pecora?"
date: 2026-12-11
tags: [AI locale, ComfyUI, Code as Pixels, Ideogram, FLUX, generative AI, harness]
excerpt: "Da Code as Pixels al Magic Prompt di Ideogram in ComfyUI, un modo per capire quanto conta il software che gira attorno ai modelli di immagini."
author: alessio
classes: wide
header:
  overlay_image: /assets/images/chi-ha-tolto-la-quinta-pecora/overlay.jpg
  overlay_filter: 0.5
---

Il prompt chiede quattro pecore e una tromba. FLUX ne sta disegnando cinque. A questo punto succede una cosa che, quando usiamo un generatore di immagini, di solito ci è preclusa. Qualcuno guarda l’immagine prima che sia finita, prende la pecora di troppo e la cancella. Poi FLUX riprende a lavorare.

Quel qualcuno è un modello vision-language, cioè un modello che può leggere il prompt e guardare l’immagine. Per togliere la pecora scrive uno script Python che campiona un po’ di prato e di cielo e li usa per coprire l’animale sulla destra. È un ritocco che potremmo fare a mano in Photoshop. FLUX rifinisce il risultato. L’esempio viene da *Code as Pixels*, un preprint di dicembre 2026. Nella demo si può passare dal risultato alla bozza fatta con Python, vedere la maschera e seguire i due rami della generazione. [Demo di Code as Pixels](https://hongyang-du.github.io/code_as_pixels/) · [Paper](https://arxiv.org/abs/2612.17346)

Quello che mi interessa è che **i pesi di FLUX sono gli stessi prima e dopo**. Se il risultato migliora perché qualcuno si accorge dell’errore e può intervenire, quanto del vantaggio che attribuiamo a un servizio come Nano Banana o GPT Image dipende dal modello che disegna, e quanto dal sistema che lo fa lavorare?

## Come si corregge un’immagine mentre si sta formando

Nella demo delle pecore, allo step 34 il sampler usa la previsione corrente di FLUX per stimare come apparirebbe l’immagine a fine denoising. Il VAE decodifica quella stima in un’anteprima che l’agente può guardare. Lo script restituisce una nuova immagine RGB, e confrontando i pixel prima e dopo il ritocco il sistema ricava la zona da aggiornare. [Code as Pixels, metodo](https://arxiv.org/html/2612.17346v1#S3)

Il VAE ricodifica la bozza e il sampler la riporta al livello di rumore dello step 30. La correzione entra nella regione indicata dalla maschera, mentre attorno si conserva il latente di riferimento. Ripartire un po’ prima dà a FLUX margine per raccordare prato e cielo. L’idea di far rifinire una bozza alla diffusione era già in SDEdit nel 2021. La combinazione interessante qui è far scrivere il ritocco a un agente che ha visto un errore e innestarlo nella generazione già in corso. [Demo della pipeline](https://hongyang-du.github.io/code_as_pixels/#how) · [SDEdit](https://arxiv.org/abs/2108.01073)

Il dato che terrei del paper è il confronto con gli stessi pesi. Su GenEval 2, che misura la capacità di rispettare richieste di composizione, Qwen-Image passa da 41,18 a 77,98. Su DPG-Bench, invece, il punteggio si muove appena. Il beneficio dipende dal problema. Contare oggetti o rispettare la loro posizione è proprio il tipo di compito in cui una correzione esplicita può fare la differenza. Nei test il ruolo dell’agente è affidato a GPT‑6.2 Sol, quindi quei numeri descrivono l’intera pipeline. [Code as Pixels, Tabella B](https://arxiv.org/html/2612.17346v1#A3)

## Che cosa stiamo confrontando quando diciamo «Nano Banana contro FLUX»?

Google documenta che i modelli Gemini per immagini possono produrre immagini intermedie, le *thought images*, per verificare composizione e logica prima dell’output finale. Con Nano Banana 3 espone anche la selezione degli oggetti e la scomposizione in livelli. OpenAI documenta che il Thinking di ChatGPT Images 2.0 può usare strumenti, tra cui la ricerca web, e generare più immagini da una richiesta. Nell’API di GPT‑Image‑2.6 c’è anche un parametro, `complexity`, che regola quanto il modello pianifica prima del rendering. [Gemini API](https://aistudio.google.com/docs/image-generation#thinking-process) · [Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) · [ChatGPT Images 2.0](https://deploymentsafety.openai.com/chatgpt-images-2-0/image-provenance) · [GPT Image API](https://developers.openai.com/api/docs/guides/image-generation)

Il vantaggio di un servizio del genere è che posso fare una richiesta e lasciare a lui il lavoro di coordinare questi passaggi. Quello che resta opaco è il percorso dalla bozza al risultato. Per tornare alle pecore, potrei generare una prima immagine completa, farla controllare a un modello che sa contare e lanciare un secondo passaggio di editing. Oppure potrei intervenire sul latente prima di finire, come nel paper. Le due immagini finali potrebbero sembrare uguali. Per attribuire a un servizio il meccanismo preciso di Code as Pixels servirebbe sapere come riusa gli stati intermedi.

## In ComfyUI una parte del sistema è già sul canvas

Il template ufficiale di **Ideogram 4.6 Dev** è un buon esempio. Il nodo `Ideogram 4.6 Magic Prompt` usa Qwen3-VL-8B con una LoRA specifica per trasformare una richiesta breve in una caption JSON strutturata per Ideogram. Nella generazione può descrivere esplicitamente soggetti, composizione, colori e testo da renderizzare. Nel template di editing vede anche l’immagine di riferimento, così può formulare cosa cambiare e quali elementi conservare. Il testo passa poi al text encoder Qwen3-VL senza la LoRA di riscrittura, che lo trasforma nel condizionamento per il generatore. È un passaggio locale, e nel template puoi **vedere il testo effettivo e disattivare la riscrittura**. È comodo se hai già preparato il prompt o vuoi controllare parola per parola una scritta. [Documentazione Ideogram per ComfyUI](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy#magic-prompt) · [Template di generazione](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_ideogram_4_6_text_to_image.json)

Nel template di editing c’è un secondo esempio, `Ideogram 4.6 Snapback`. Interviene **dopo** la generazione. Confronta il risultato con l’immagine di riferimento e ripristina pixel originali nelle zone che stima poco cambiate. Il parallelo con il paper sta nel separare il ritocco dalla conservazione del resto dell’immagine. Magic Prompt interviene sul testo prima del sampling, Snapback sui pixel dopo, Code as Pixels durante la generazione. Sono punti diversi in cui il workflow può influire sul risultato. [Template di editing](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_ideogram_4_6_image_edit.json)

Qui vedo la continuità con i workflow a base di Qwen3-VL e Z-Image che avevo provato sul blog. Già lì il modello che guardava l’immagine e preparava il prompt poteva essere diverso da quello che generava. In questo senso un workflow ComfyUI svolge già parte del lavoro di un *harness*, cioè del software che decide quali componenti chiamare, con quali dati e in che ordine. Nel grafo puoi vedere il passaggio che vuoi misurare, modificare o saltare. [L’esperimento con Qwen3-VL e Z-Image](https://aladinodigitale.it/2026/01/07/modelli-vl-meta-prompting-diritti-immagini.html)

## E se fosse un agente a pilotare il workflow?

Prendiamo una copertina con un titolo, un volto di riferimento e un layout da rispettare. Un harness esterno può mandare un workflow a ComfyUI, leggere il risultato e verificare il titolo con OCR. Se la scritta è sbagliata, può scegliere un nuovo giro di editing locale o comporla direttamente quando serve esattezza tipografica. Se il risultato supera i controlli, può fermarsi. Il grafo esegue le operazioni. L’harness decide **quando** eseguirle e con che budget di tentativi. Per un primo esperimento bastano l’API di ComfyUI e il controllo sull’output. Per replicare il rewind di Code as Pixels serve in più un sampler che esponga e permetta di modificare il latente intermedio. [API di ComfyUI](https://docs.comfy.org/development/comfyui-server/comms_routes) · [Implementazione di Code as Pixels](https://github.com/Hongyang-Du/code_as_pixels)

È questo che trovo interessante quando posso usare i pesi aperti in un workflow che controllo. Posso tenere fermo il checkpoint di Ideogram, usare lo stesso seed di generazione e cambiare solo Magic Prompt, poi leggere la caption e capire che cosa è successo. Oppure posso tenere ferma la generazione e misurare quante copertine recupero aggiungendo una verifica del testo. Se la quinta pecora sparisce, mi interessa poter risalire al passaggio che l’ha tolta. È quel passaggio che posso migliorare, sostituire o riusare con il prossimo modello.
