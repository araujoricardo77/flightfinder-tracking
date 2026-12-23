# Flight Finder – Rastreador para Windows

Programa que fica perto do relógio do Windows, lê o Microsoft Flight Simulator 2020 ou 2024 (pela SimConnect) e registra os seus voos sozinho no [Flight Finder](https://rfa-personal-flightfinder.beta.agro.rocks/): a saída do portão, a decolagem, o pouso, a chegada, o toque no pouso e o caminho voado.

## Baixar

Clique em **[FlightFinderRastreador-win-x64.zip](FlightFinderRastreador-win-x64.zip)** e depois no botão de download (a setinha à direita).

Link direto, o mesmo do botão **Baixar o rastreador** do app:
https://github.com/araujoricardo77/flightfinder-tracking/raw/main/FlightFinderRastreador-win-x64.zip

## Instalar

1. Descompacte o .zip numa pasta sua (por exemplo, `Documentos\FlightFinder`).
2. Dê dois cliques em `FlightFinderRastreador.exe`. Não precisa instalar nada.
3. Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações** e depois em **Executar assim mesmo** (o programa não tem assinatura paga).
4. O rastreador precisa da `SimConnect.dll`, que vem com o SDK do MSFS: no simulador, ligue o Modo de desenvolvedor e use **Help › SDK Installer**.
5. Toque em **Parear** e autorize o computador no Flight Finder, entrando com a sua conta.

O guia completo está no app, em **Documentação › Rastreador para Windows**.

Precisa do Windows 10 ou 11 de 64 bits. Não funciona no Xbox nem no PS5.

## Versões

| Versão | Data       | O que mudou |
| ------ | ---------- | ----------- |
| 1.2.0  | 23/12/2026 | Meus cenários: lê os pacotes da pasta Community do MSFS (ao abrir, uma vez por dia e pelo menu **Ler os meus cenários agora**) e manda ao site só os códigos ICAO, para o filtro e a marca de cenário. Pode desligar em Configurações. |
| 1.1.0  | 23/12/2026 | Passa para o .NET 10 e fica menor (46 MB). O token e os voos guardados no PC continuam valendo. |
| 1.0.0  | 23/12/2026 | Primeira versão: pareamento, registro do voo, toque no pouso, trilha, posição ao vivo e voo de teste. |

Para conferir se o arquivo chegou inteiro, o SHA-256 do `FlightFinderRastreador-win-x64.zip` 1.2.0 é:

```
a29fce2e6750627a7a00898f9736b8de95575f1a6d9992a822e7e3cc0f388d58
```
