# Flight Finder – Rastreador para Windows

Programa que fica perto do relógio do Windows, lê o Microsoft Flight Simulator 2020 ou 2024 (pela SimConnect) e registra os seus voos sozinho no [Flight Finder](https://rfa-personal-flightfinder.beta.agro.rocks/): a saída do portão, a decolagem, o pouso, a chegada, o toque no pouso e o caminho voado.

## Baixar

Clique em **[FlightFinderRastreador-win-x64.zip](FlightFinderRastreador-win-x64.zip)** e depois no botão de download (a setinha à direita).

Link direto, o mesmo do botão **Baixar o rastreador** do app:
https://github.com/araujoricardo77/flightfinder-tracking/raw/main/FlightFinderRastreador-win-x64.zip

## Instalar

1. Descompacte o .zip numa pasta sua (por exemplo, `Documentos\FlightFinder`). Desde a versão 1.3.0 vem uma pasta com o `.exe` e muitos arquivos `.dll`: deixe tudo junto.
2. Dê dois cliques em `FlightFinderRastreador.exe`, dentro da pasta. Não precisa instalar nada.
3. Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações** e depois em **Executar assim mesmo** (o programa não tem assinatura paga).
4. O rastreador precisa da `SimConnect.dll`, que vem com o SDK do MSFS: no simulador, ligue o Modo de desenvolvedor e use **Help › SDK Installer**.
5. Toque em **Parear** e autorize o computador no Flight Finder, entrando com a sua conta.

O guia completo está no app, em **Documentação › Rastreador para Windows**.

Precisa do Windows 10 ou 11 de 64 bits. Não funciona no Xbox nem no PS5.

## Atualizar

1. Clique com o botão direito no ícone do rastreador (perto do relógio) e escolha **Sair**. Prefira atualizar fora de um voo (desde a 1.5.0 ele aguenta a troca no meio do voo; as anteriores perdem a origem).
2. Descompacte o .zip novo por cima da pasta antiga (escolha **Substituir**). Vindo da 1.2.0 ou antes, pode apagar o `.exe` antigo e usar uma pasta nova.
3. Abra o `FlightFinderRastreador.exe`. O pareamento continua; não precisa parear de novo.

Se o antivírus acusar o rastreador, é alarme falso (o programa não tem assinatura paga): restaure o arquivo da quarentena e crie uma exceção para a pasta. A 1.3.0 vem em pasta justamente para isso acontecer bem menos: 218 dos 221 arquivos levam a assinatura da Microsoft.

## Versões

| Versão | Data       | O que mudou                                                                                                                                                                                                                                                                                                                      |
| ------ | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.8.0  | 27/12/2026 | Botão **Conferir de novo** na janela (refaz a conferência antes de decolar na hora). Lê a **capacidade do tanque**, para o app dizer quanto abastecer ou tirar. Manda a **saúde das leituras** (FPS, GPU, memória de vídeo, AIRAC, combustível, peso e tanque) para o Diagnóstico do site mostrar o que funciona no seu computador. |
| 1.7.1  | 27/12/2026 | **Conferência antes de decolar sempre em dia**: no portão, ela é refeita quando você troca o avião ou a pintura, abastece ou muda o peso (20 s depois) e, sem mudança, a cada minuto, para pegar o plano novo do SimBrief ou a troca de aeronave feita no site. Antes era feita uma vez só e a janela ficava com o resultado velho. O aviso da bandeja só repete quando o resultado muda. |
| 1.7.0  | 27/12/2026 | Lê o **AIRAC** instalado no simulador (pacote `navigraph-navdata` da pasta Community) e manda ao site, que compara com o ciclo em vigor e com o do SimBrief. Mede o **desempenho do computador** durante o voo: quadros por segundo do simulador, uso da GPU e memória de vídeo (pelos contadores do próprio Windows 10/11, sem instalar nada); os números aparecem no voo ao vivo e na caixa-preta. Se uma leitura não funcionar no seu PC, o campo fica vazio e o resto continua igual. Pede o site na versão 1.50.0. |
| 1.6.0  | 25/12/2026 | Caixa-preta: o voo vai ao site com as leituras do avião em todas as fases (velocidade, altitude, razão, flaps, trem, luzes, piloto automático, vento, força G…); no site, o voo ganha a caixa-preta, o boletim por fase, a nota da aproximação e do táxi e o vídeo do voo. Leitura que o avião não fornece aparece como **Não disponível** e não conta na nota. Avisos falados (250 nós abaixo de 10.000 pés, inclinação, aproximação não estabilizada, trem), que desligam em **Configurações…**. Conferência antes de decolar (avião, combustível, peso e matrícula contra a reserva ou o SimBrief). Pergunta de onde o voo saiu quando abre com o avião no ar. Janela e avisos na língua escolhida no site (português, inglês, espanhol ou árabe). |
| 1.5.0  | 25/12/2026 | Voo retomado: guarda o voo a cada 20 segundos e, se o rastreador fechar no meio do voo (sair, atualizar, Windows reiniciar ou simulador fechar), continua de onde parou ao ser aberto de novo em até 30 minutos, com o mesmo avião. A posição ao vivo não some ao fechar. O aviso de versão nova só aparece fora de um voo.      |
| 1.4.1  | 24/12/2026 | Correção: com o MSFS 2024 ainda carregando, o rastreador às vezes não percebia que o simulador tinha ligado (o diagnóstico dizia SimConnect desligado e o voo subia sem o nome do simulador). O diagnóstico vai ao site na hora em que o simulador liga ou fecha.                                                                |
| 1.4.0  | 24/12/2026 | Diagnóstico: ao abrir, a cada 5 minutos e logo depois de um erro, manda ao site como está (versão, SimConnect, fila, voo em andamento, Windows, pasta Community e os últimos 20 erros, só o texto). No site, **Rastreador › Diagnóstico** mostra as verificações com o que fazer.                                                |
| 1.3.0  | 23/12/2026 | Vem em pasta (menos alarme falso de antivírus). Avisa quando sai versão nova. A janela mostra qual voo de Meus voos o site acha que você está voando e ganha o botão **Ler os meus cenários**. A posição ao vivo leva o destino do plano do SimBrief. O voo vai com o ponto exato do toque, para o **Pouso em detalhe** do site. |
| 1.2.0  | 23/12/2026 | Meus cenários: lê os pacotes da pasta Community do MSFS (ao abrir, uma vez por dia e pelo menu **Ler os meus cenários agora**) e manda ao site só os códigos ICAO, para o filtro e a marca de cenário. Pode desligar em Configurações.                                                                                           |
| 1.1.0  | 23/12/2026 | Passa para o .NET 10 e fica menor (46 MB). O token e os voos guardados no PC continuam valendo.                                                                                                                                                                                                                                  |
| 1.0.0  | 23/12/2026 | Primeira versão: pareamento, registro do voo, toque no pouso, trilha, posição ao vivo e voo de teste.                                                                                                                                                                                                                            |

Para conferir se o arquivo chegou inteiro, o SHA-256 do `FlightFinderRastreador-win-x64.zip` 1.8.0 é:

```
22c3641a4bd8926fbcfd9b86287258a101fb34396e1e75162bead9d3e9b6648c
```
