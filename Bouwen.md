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


### Oplossing

Uiteindelijk kwam het dat ik 'service unavailable' kreeg doordat ik ejs gebruikte in de views map. Ik had een html bestand moeten maken en in de public map moeten zetten. Ik ben heel blij dat het probleem is opgelost en dat mijn chatroom nu online te bekijken is.
