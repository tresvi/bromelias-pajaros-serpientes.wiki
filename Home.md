Welcome to the Construct3_WebSocketsServer_ToSerial wiki!

# Titulo principal


## Basic diagram


```mermaid
---
config:
  theme: default
  look: classic
---

flowchart LR
 subgraph Browser["Browser (Chrome/Edge/etc)"]
        Cons3App["fa:fa-shapes Construct3 App"]
  end
 subgraph So["Operating System (Windows/Linux/MacOS)"]
        Browser
        WsS["fa:fa-code Websocket Server (NODE.JS)"]
  end
    Cons3App <--WebSocket--> WsS
    WsS <-- Serial COM Port --> Arduino["fa:fa-bolt Arduino"]

    style Browser stroke:#000000, fill:#FFFFFF
    style So stroke:#000000, fill:#FFFFFF
%%    style E color:#FFFFFF, fill:#AA00FF, stroke:#AA00FF
%%    style G color:#FFFFFF, stroke:#00C853, fill:#00C853
%%    style I color:#FFFFFF, stroke:#2962FF, fill:#2962FF
%% Ver asistente grafico de Mermaid en https://www.mermaidchart.com/play


```