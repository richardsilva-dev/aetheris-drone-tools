# Aetheris Drone Tools

Ferramentas iniciais para investigar a câmera e a conectividade de um drone de consumo usando Python. O primeiro componente recebe o fluxo RTSP da câmera em modo **somente leitura**.

> **Estado do projeto:** estágio inicial de investigação. A recepção de vídeo foi testada manualmente no VLC pelo mantenedor. A compatibilidade do protocolo de controle, o modelo exato do drone e a possibilidade de autonomia ainda não foram confirmados.

## Objetivos da primeira etapa

- Abrir o fluxo RTSP sem depender do aplicativo RC UFO.
- Exibir os frames recebidos usando OpenCV.
- Medir FPS aproximado durante a sessão.
- Opcionalmente gravar o vídeo recebido.
- Salvar métricas e o resultado da sessão em JSON para diagnóstico.
- Encerrar a captura com segurança ao pressionar `q` ou `Esc`.
- Abrir a visualização em janela redimensionável para facilitar a inspeção do vídeo.
- Manter a recepção de vídeo separada de qualquer futuro módulo de controle de voo.

## Evidências e configuração conhecida

| Item | Estado |
|---|---|
| Aplicativo usado | RC UFO, versão 1.9.7 (informado pelo mantenedor) |
| Rede e endereço do dispositivo | Configuração local, variável entre sessões e não publicada neste README |
| Fluxo RTSP | Configure localmente por argumento ou variável de ambiente; não versione o endpoint real |
| VLC recebe a imagem | Testado manualmente com sucesso pelo mantenedor |
| Captura e gravação pelo PC | Teste manual informado pelo mantenedor; cerca de 3,9 mil frames gravados |
| Qualidade do transporte RTSP | Ainda precisa de investigação; o log mostra frames descartados e resposta `461 Unsupported Transport` |
| Protocolo de comandos | Não identificado; não enviar comandos |
| Modelo exato / placa / firmware | Ainda não confirmados |

Não publique SSIDs, endereços privados, caminhos RTSP reais, credenciais ou tokens em documentação, issues ou logs. Os dados de rede podem mudar entre sessões ou variantes do drone. Use placeholders nos exemplos e configure o endpoint real somente no ambiente local.

## Requisitos

- Windows 10/11, Linux ou macOS.
- Python 3.10 ou superior.
- Acesso à rede Wi-Fi do drone.
- OpenCV (`opencv-python`).

## Instalação no Windows (PowerShell)

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

Se a ativação do ambiente virtual for bloqueada pela política do PowerShell, execute os comandos usando diretamente `.\.venv\Scripts\python.exe`.

## Executar o receptor

Conecte o computador à rede Wi-Fi do drone e informe o endpoint RTSP observado na sua sessão. Não reutilize endereços de exemplos como se fossem universais:

```powershell
python -m aetheris_drone --url "rtsp://<DEVICE_HOST>:<PORT>/<STREAM_PATH>"
```

Para gravar a sessão:

```powershell
python -m aetheris_drone --url "rtsp://<DEVICE_HOST>:<PORT>/<STREAM_PATH>" --record recordings/teste.mp4
```

Para gerar um relatório JSON da mesma origem:

```powershell
python -m aetheris_drone --url "rtsp://<DEVICE_HOST>:<PORT>/<STREAM_PATH>" --stats-json recordings/diagnostico.json
```

As opções podem ser combinadas:

```powershell
python -m aetheris_drone --url "rtsp://<DEVICE_HOST>:<PORT>/<STREAM_PATH>" --record recordings/teste.mp4 --stats-json recordings/diagnostico.json
```

A janela começa em 960×540 pixels e pode ser redimensionada ou maximizada. Para escolher outro tamanho inicial:

```powershell
python -m aetheris_drone --window-size 1280x720
```

O relatório registra `read_ended` quando o leitor OpenCV deixa de fornecer frames. A API `VideoCapture.read()` não permite distinguir, por si só, um fim normal do fluxo de uma desconexão; portanto, esse estado não deve ser interpretado como diagnóstico definitivo da causa.

Para encerrar, pressione `q` ou `Esc` na janela do vídeo. O registro de aproximadamente 3,9 mil frames confirma uma captura manual bem-sucedida; os avisos de pacotes descartados ainda precisam ser investigados antes de usar o vídeo como base para navegação.

## Estrutura

```text
aetheris-drone-tools/
├── docs/
│   ├── ARCHITECTURE.md
│   └── SAFETY.md
├── src/
│   └── aetheris_drone/
│       ├── __init__.py
│       ├── __main__.py
│       ├── cli.py
│       ├── reporting.py
│       └── video.py
├── tests/
│   ├── test_cli.py
│   ├── test_reporting.py
│   └── test_video.py
├── .gitignore
├── LICENSE
├── pyproject.toml
└── README.md
```

## Testes

```powershell
python -m pytest
```

Os testes atuais verificam configuração, cálculos auxiliares, fluxo da CLI e geração do relatório. Eles não substituem um teste de conexão com o drone real.

## Limites desta versão

- Não controla motores, hélices, direção, altitude ou trajetória.
- Não envia pacotes UDP/TCP ao drone.
- Não implementa reconhecimento de obstáculos, SLAM, VIO ou navegação autônoma.
- FPS medido é uma estimativa local da taxa de frames entregues pelo OpenCV; não é uma medição calibrada de latência ponta a ponta.
- A gravação depende dos codecs disponíveis na instalação do OpenCV.
- O relatório descreve o comportamento observado pelo processo; não determina a causa física ou de rede de uma interrupção RTSP.

## Próximas etapas

O plano incremental está em [docs/ROADMAP.md](docs/ROADMAP.md). A prioridade seguinte é medir a qualidade do enlace e registrar o modelo exato do equipamento. Sinal Wi-Fi pode indicar qualidade da conexão, mas não é uma medida confiável de distância.

## Licença

MIT. Consulte [LICENSE](LICENSE).

## Desenvolvimento com IA e estado do projeto

**Transparência sobre a autoria:** este repositório foi desenvolvido com participação substancial de ferramentas de inteligência artificial. A implementação e parte relevante da documentação foram geradas e refinadas iterativamente por IA; o mantenedor não escreveu sozinho, manualmente, toda a base de código. Sua participação consistiu em definir o objetivo, fornecer contexto e requisitos, estabelecer limites de segurança, orientar as etapas por prompts, revisar os resultados e solicitar ajustes e validações.

O processo foi conduzido em tarefas delimitadas, com instruções que apresentavam o contexto do repositório, o comportamento esperado, as restrições técnicas, os critérios de aceitação e os testes desejados. As respostas eram avaliadas e refinadas conforme os resultados de testes, verificações estáticas e revisões da documentação. Neste projeto, uma restrição central foi manter a captura de vídeo em modo somente leitura e separar claramente qualquer investigação futura de um possível controle de voo. Testes de hardware e confirmação do comportamento com o equipamento real continuam dependendo de execução e avaliação humanas.

Não foi mantido um registro completo e auditável de todos os prompts em sua forma literal. Portanto, esta seção descreve honestamente a metodologia e os tipos de instruções utilizados, mas não apresenta transcrições inventadas como se fossem os prompts originais.

**Estado:** o projeto permanece incompleto e em estágio experimental. A captura RTSP e os recursos descritos neste README não significam que o protocolo de controle do drone foi identificado, nem que exista controle autônomo, navegação ou validação abrangente em hardware real. Há questões técnicas e testes pendentes.

**Continuidade e licença:** o repositório está disponível sob a licença MIT já incluída. Qualquer pessoa pode estudar, utilizar, modificar, distribuir ou dar continuidade ao projeto conforme os termos dessa licença e as licenças de eventuais dependências. Revisões, melhorias e validações independentes são bem-vindas.
