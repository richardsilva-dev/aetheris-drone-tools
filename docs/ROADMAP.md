# Plano incremental do Aetheris Drone Tools

Este documento reúne os objetivos informados pelo mantenedor e separa evidências observadas de hipóteses. O software permanece em modo de recepção até que o equipamento, sua interface de controle e suas proteções sejam identificados.

## Evidências atuais

- O PC conectou à rede Wi-Fi criada pelo drone.
- O mantenedor informou que o fluxo foi exibido e que uma gravação terminou com aproximadamente 3,9 mil frames.
- A imagem apareceu em uma janela pequena; o programa agora abre uma janela redimensionável.
- O log também contém `Missing packets; dropping frame`, `RTP timestamps don't match` e `461 Unsupported Transport`. A sessão funciona, mas esses avisos indicam que a estabilidade e a negociação RTSP precisam de investigação.
- O controle pelo rádio original funcionou durante o teste. Isso confirma o funcionamento do controle original; não demonstra que o PC consegue enviar comandos ao drone.

## Fase 1 — vídeo e conectividade somente leitura

- [x] Abrir e gravar o fluxo RTSP.
- [x] Exibir o vídeo em uma janela redimensionável e permitir escolher o tamanho inicial.
- [x] Gerar um relatório JSON de cada sessão.
- [ ] Comparar sessões curtas e longas para medir FPS, falhas de leitura e duração.
- [ ] Investigar a negociação de transporte RTSP e os quadros perdidos sem enviar comandos ao drone.
- [ ] Registrar intensidade do sinal Wi-Fi quando disponível no sistema operacional.

RSSI ou qualidade do sinal deve ser apresentado como indicador do enlace. Não deve ser convertido em metros sem calibração e validação no ambiente; paredes, antena, orientação e interferência mudam essa relação.

## Fase 2 — identificar hardware e telemetria

Antes de implementar controle, registrar fabricante, modelo exato, revisão, firmware, aplicativo usado, controladora e documentação oficial disponível. Verificar se existe uma API documentada para estado de bateria, altitude, velocidade, posição, orientação, comandos de emergência e retorno seguro.

Não deduzir protocolo de controle a partir da rede Wi-Fi ou do fluxo RTSP. Não transmitir pacotes de comando enquanto o protocolo e os comportamentos de failsafe não forem conhecidos.

## Fase 3 — interface de missão e simulador

Construir primeiro uma representação sem conexão com o drone físico:

- mapa ou planta do ambiente com origem, escala, zonas proibidas e ponto de pouso;
- lista de pontos de passagem e trajetória visualizada em tempo real;
- estado simulado de bateria e regra de retorno ao ponto de pouso;
- pausa, cancelamento e perda simulada de enlace;
- registro reproduzível da missão e da posição estimada.

O ponto de retorno deve ser apenas uma configuração visual até que o equipamento prove suportar essa função com segurança. O simulador não demonstra que o drone real tenha posicionamento ou capacidade de pouso preciso.

## Fase 4 — estimativa de posição e percepção

Avaliar separadamente as possibilidades de mapear cômodos em 3D, detectar obstáculos e acompanhar uma pessoa mantendo distância. A câmera de vídeo, sozinha, não fornece profundidade métrica nem posição absoluta. Essas funções dependem de sensores, calibração, movimento observável e validação; se faltar suporte, manter as funções apenas no simulador.

Qualquer visualização de trajetória física deve distinguir posição medida, estimada e desconhecida. O vídeo recebido não deve ser usado como prova de localização do drone.

## Fase 5 — integração de controle em etapas

Somente após documentação verificável e testes no simulador, planejar uma integração isolada do receptor de vídeo. Revisar comandos, limites, cancelamento, perda de enlace, bateria e parada de emergência antes de qualquer teste físico. Começar com ambiente controlado e hélices removidas quando apropriado; não testar autonomia perto de pessoas ou em espaço público.

Missões externas, percurso por cidade e mapeamento urbano ficam para uma etapa posterior, que exige posicionamento adequado, avaliação de alcance, energia de retorno, geofencing e revisão das regras aplicáveis.

## Protocolo de validação de sessões RTSP

Consulte [RTSP_SESSION_TEST_PLAN.md](RTSP_SESSION_TEST_PLAN.md) antes de coletar evidências de estabilidade. O protocolo mantém a operação somente leitura, separa preview de gravação e define como registrar falhas sem inferir causas não comprovadas.

## Informações que ainda faltam

- fabricante e modelo exatos do drone;
- versão de firmware e identificação da controladora;
- se a câmera é fixa ou possui mecanismo de inclinação;
- duração real da bateria por sessão e se o drone expõe telemetria de bateria;
- dimensões e um ponto inicial conhecido para a planta do ambiente doméstico.
