Bij het bouwen van de chatroom heb ik eerst het voorbeeld uit de les van Justus overgenomen:

* [Les voorbeeld](https://github.com/ju5tu5/barebonechat)

Het voorbeeld werkte op mijn localhost heel goed, maar omdat het bij het integreren fout gaat en ik service unavailable kreeg heb ik besloten om de tutorial op te volgen van socket.io:

* [tutorial socket.io](https://socket.io/get-started/chat)

Ik had al Justus zijn code even in de comments gezet zodat ik een soort van opnieuw kan beginnen.

### require

Ik kreeg een error dat ik geen require kon gebruiken, en dat ik ipv hiervan import moet gebruiken, dit schijnt te komen doordat ik es module gebruik ipv commonjs module, hier begrijp ik nog niet zoveel van. Bekijk de code hieronder:

```JS

// require werkt bij mij niet
const express = require('express');
const app = express();
const http = require('http');
const server = http.createServer(app);

// Dus moet ik import gebruiken
import express from 'express';
import http from 'http'
```

Na deze error kreeg ik allemaal andere error die ik echt niet begreep. En hierdoor kan ik dus deze tutorial niet volgen. Daarom heb ik alles maar weer verwijderd en de code van Justus opnieuw teruggebracht omdat deze wel gewoon werkt op mijn localhost.


### Oplossing service unavailable

Uiteindelijk kwam het dat ik 'service unavailable' kreeg doordat ik ejs gebruikte in de views map. Ik had een html bestand moeten maken en in de public map moeten zetten. Ik ben heel blij dat het probleem is opgelost en dat mijn chatroom nu online te bekijken is.

### Naam weergeven in chat

Het leek mij leuk om te maken in de chat dat je ook een naam kan opgeven en dat die te zien gaat zijn bij het chatbericht.
Om dit te maken heb ik de volgende code geschreven:

```JS
let naam = document.querySelector('#naam')
let bericht = document.querySelector('#bericht')

form.addEventListener('submit', (event) => {
  event.preventDefault()
  if (input.value) {
    socket.emit('message', {
    naam: naam.value,
    bericht: bericht.value
  }),
    input.value = ''
  }
})

socket.on('message', (message) => {
  addMessage(`${message.naam}: ${message.bericht}`)
})
```

In deze code heb ik variabelen gemaakt van de naam en bericht input. Daarna als er op send gedrukt word er een functie in wekring gebracht.
` event.preventDefault()` Deze code betekend dat niet het standaard gedrag wordt uitgevoerd waarbij de pagina opnieuw wordt herladen. Dus de pagina wordt hierdoor niet opnieuw herladen. Daarna wordt gecontroleerd met een if statement of de input value heeft. Daarna worden aan de variabelen naam en bericht de waarden ervan toegevoegd die zijn ingevult in het form. Met het laatste stukje code koppel je de naam en bericht aan elkaar waardoor het op het scherm te zien is.


### Tijd toevoegen aan bericht

Ik wilde graag het tijdstip van verzenden meegeven aan het bericht. Ik vroeg het aan chatgpt.
Ik heb een nieuwe variabele gemaakt:

`const currentTime = new Date().toLocaleTimeString('nl-NL', { hour: 'numeric', minute: 'numeric' });`

Deze variabele staat voor de huidige tijd. Daarna heb ik de volgende code toegevoegd aan de functie addmessage:

```JS
function addMessage(message) {
  messages.appendChild(Object.assign(document.createElement('li'), { textContent: message }))
  messages.appendChild(Object.assign(document.createElement('span'), { textContent: currentTime }));
  messages.scrollTop = messages.scrollHeight
}
```

In deze code is te zien dat er een span element wordt aangemaakt waar de huidige tijd wordt meegegeven. Het lukt nu om de huidige tijd erbij te vermelden, maar helaas blijft de tijd hetzelfde aan het eerst verstuurde bericht. Dus dat moet ik nog even gaan oplossen.

Dat de tijd hetzelfde blijft komt doordat de variabele tijd maar 1x wordt opgehaalt, namelijk wanneer de pagina wordt geladen. Daarom is het belangrijk om de variabele die de tijd ophaalt binnen de functie addmessage te zetten:

```JS
function addMessage(message) {
  const currentTime = new Date().toLocaleTimeString('nl-NL', { hour: 'numeric', minute: 'numeric' });
  messages.appendChild(Object.assign(document.createElement('li'), { textContent: message }))
  messages.appendChild(Object.assign(document.createElement('span'), { textContent: currentTime }));
  messages.scrollTop = messages.scrollHeight
}
```

### Aantal connecties weergeven

Het leek mij leuk om het aantal connecties weer te geven. Met behulp van chatgpt is dit mij gelukt.
Ik heb eerst de volgende code meegegeven in de html:

```HTML
<p id="connection-count">Personen online: 0</p>
```
Daarna heb ik in de index.js de volgende code meegegeven:

```JS
ioServer.on('connection', (client) => {
  // Tel er 1 connectie bij op
  connections++
 
  // Log de connectie naar console
  console.log(`user ${client.id} connected, total connections ${connections}`)

    // Stuur het aantal connecties naar alle clients
    ioServer.emit('connectionCount', connections);
```

Daarna heb ik de volgende code in de script.js gezet:

```JS
// Met het onderstaande word het aantal connecties bijgewerkt
socket.on('connectionCount', (count) => {
  const connectionCountElement = document.querySelector('#connection-count')
  if (connectionCountElement) {
    connectionCountElement.textContent = `Personen online: ${count}`
  }
})
```

Hiermee zie je gelijk als er iemand online komt.

### realtime animatie

Ik wil een kleine animatie laten afspelen als iemand de chatroom binnenkomt. Tot nu toe is het mij gelukt om een animatie te laten afspelen als er een bericht wordt verstuurd. dit het ik gemaakt door een animatie aan CSS toe te voegen en de volgende code in de script.js toe te voegen:

```JS
const logo = document.querySelector('.logo')
socket.on('message', (message) => { 
  addMessage(`${message.naam}: ${message.bericht}`)
  logo.classList.add('animatie')

  // Verwijder de 'animatie' klasse na een korte vertraging
  setTimeout(() => {
    logo.classList.remove('animatie');
  }, 1000); // Verander de vertraging (in milliseconden) naar jouw wens
})
```

setTimeout heb ik geleerd van de chatgpt. Dankzij deze code word na 1 seconde (1000 miliseconde) de animatie weer verwijderd in de CSS code. Elke keer als er een bericht word verstuurd word ook weer de class van de animatie toegevoegd en wordt de animatie uitgevoerd.

Door de code voor de animatie toe te voegen aan de socket.on van de connectioncount wordt de animatie uitgevoerd elke keer wanneer iemand connect of disconnect van de chatroom. Bekijk de volgende code:

```JS
// Met het onderstaande word het aantal connecties bijgewerkt
socket.on('connectionCount', (count) => {
  const connectionCountElement = document.querySelector('#connection-count')
  if (connectionCountElement) {
    connectionCountElement.textContent = `Personen online: ${count}`
  }

  logo.classList.add('animatie')

  // Verwijder de 'animatie' klasse na een korte vertraging
  setTimeout(() => {
    logo.classList.remove('animatie');
  }, 1000); // Verander de vertraging (in milliseconden) naar jouw wens
})
```