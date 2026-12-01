# Protocolo de validação de sessões RTSP — somente leitura

Este protocolo padroniza a coleta de evidências da recepção de vídeo. Ele não envia comandos ao drone, não faz varredura ativa de portas, não tenta identificar o protocolo de controle e não habilita autonomia.

## 1. Pré-condições

Antes de cada sessão:

- Confirme que o computador está conectado à rede Wi-Fi pretendida e que a URL RTSP foi fornecida/observada pelo usuário ou pelo fabricante.
- Registre modelo, revisão de hardware e firmware somente quando puderem ser lidos com segurança em etiquetas ou documentação; use `unknown` quando não confirmados.
- Registre versão do aplicativo original, sistema operacional, versão do Python, OpenCV e backend de vídeo disponível.
- Não inclua usuário, senha, token, query ou caminho privado da URL nos relatórios compartilhados. O relatório do Aetheris deve continuar usando a URL sanitizada.
- Não altere configurações de voo, não envie pacotes UDP/TCP ao drone e não execute ferramentas de controle.

Se o equipamento apresentar aquecimento, bateria baixa, instabilidade física ou qualquer condição anormal, interrompa a sessão e siga as instruções do fabricante.

## 2. Matriz de sessões

Faça a matriz somente quando o usuário estiver presente e o equipamento estiver em condição segura. A duração de cada sessão deve respeitar os limites do fabricante e a bateria disponível; não prolongue uma sessão para cumprir uma tabela.

| Perfil | Objetivo | Duração sugerida |
| --- | --- | --- |
| Curta | Confirmar abertura, primeiros frames e encerramento | 30–60 segundos |
| Média | Observar variação de FPS, leitura e gravação | 2–5 minutos |
| Longa | Investigar estabilidade ao longo do tempo | Somente se a bateria e o fabricante permitirem |

Repita cada perfil pelo menos três vezes em condições tão semelhantes quanto possível antes de comparar resultados. Se não for seguro repetir, registre o número real de sessões; não complete dados por estimativa.

Para separar problemas de recepção e gravação, faça primeiro uma sessão sem gravação e depois outra com gravação, mantendo as demais condições semelhantes.

## 3. Dados a registrar

Para cada sessão, preserve:

- Identificador local da sessão e timestamp UTC.
- Modelo/firmware e versão do aplicativo, ou `unknown`.
- Sistema operacional, Python, OpenCV e backend de captura.
- Tipo de sessão (preview ou recording) e duração observada.
- `frames_received`, `average_fps`, `status`, `stop_reason`, `exit_code` e `cleanup_errors` do JSON.
- Se houve gravação: contêiner/codec informado, tamanho do arquivo e se o arquivo abre e reproduz até o final.
- Observações de rede disponíveis no sistema operacional, como RSSI, banda e canal, sem converter intensidade de sinal em distância.
- Mensagens de erro relevantes, removendo IPs, SSIDs, caminhos locais, credenciais e tokens antes de compartilhar.

O campo `read_ended` significa apenas que `VideoCapture.read()` deixou de fornecer frames. Ele não distingue sozinho fim normal do fluxo, perda de rede, encerramento do servidor ou incompatibilidade de transporte.

## 4. Critérios de avaliação

Não estabeleça um limite de FPS ou perda antes de obter uma linha de base real. Primeiro compare sessões equivalentes e documente a variabilidade observada.

Uma sessão só pode ser marcada como concluída quando:

1. O processo termina com o motivo esperado.
2. Os recursos são liberados e qualquer erro de limpeza aparece no relatório.
3. O JSON é válido e não contém credenciais ou tokens.
4. Se houve gravação, o arquivo abre e sua reprodução foi verificada manualmente.
5. As falhas e limitações são registradas, sem inferir causa que o log não comprova.

Não use FPS local como latência ponta a ponta calibrada nem como prova de posição, distância ou capacidade de navegação.

## 5. Classificação de falhas

| Observação | Interpretação permitida | Próxima verificação passiva |
| --- | --- | --- |
| Nenhum frame | A captura não entregou frames | Conferir URL observada, Wi-Fi e disponibilidade do fluxo |
| `read_ended` | A leitura terminou | Comparar logs e duração; não inferir a causa |
| `461 Unsupported Transport` | Houve rejeição do transporte solicitado | Registrar backend/versão e consultar documentação; não testar comandos desconhecidos |
| Frames descartados / timestamps RTP divergentes | Há indícios de irregularidade no fluxo | Comparar sessões e condições de rede |
| Falha ao abrir VideoWriter | A gravação não iniciou corretamente | Verificar codec e backend local |
| Mudança de resolução | A gravação foi interrompida para evitar arquivo inconsistente | Preservar relatório e testar apenas com arquivo separado |
| Erro de cleanup | Um recurso não confirmou liberação | Registrar recurso e mensagem; não declarar sessão plenamente limpa |

## 6. Privacidade e armazenamento

- Não versionar gravações, relatórios locais, SSIDs, endereços privados ou logs brutos.
- Compartilhar somente cópias sanitizadas e necessárias para diagnóstico.
- Não publicar imagens de pessoas, residências ou placas sem autorização.
- Preservar o relatório original localmente quando necessário para investigação; a versão compartilhada deve ser redigida.

## 7. Limites de escopo

Este protocolo cobre exclusivamente recepção, visualização, gravação e análise passiva do fluxo de vídeo. Qualquer estudo de telemetria ou controle permanece bloqueado até que modelo, firmware, protocolo documentado, failsafes e salvaguardas sejam confirmados e revisados separadamente.
