# SM-T280-OS

Projeto experimental para transformar o Samsung Galaxy Tab A 7.0 (SM-T280) em uma estação extremamente leve para testar e executar o NEXORA.

## Objetivos

- Conectar à internet por Wi-Fi.
- Baixar, instalar e executar o NEXORA no próprio tablet.
- Enviar e receber arquivos entre tablet, celular e computador.
- Testar a comunicação LinkCable entre o tablet e um celular.
- Manter o sistema tão leve quanto possível; recursos extras são opcionais.

## Hardware conhecido

| Componente | Especificação |
|---|---|
| Dispositivo | Samsung Galaxy Tab A 7.0 — SM-T280 |
| Processador | Spreadtrum SC7730SW, 4× ARM Cortex-A7 |
| Arquitetura | ARMv7, 32 bits |
| GPU | Mali-400 |
| Memória RAM | Aproximadamente 1,5 GB |
| Armazenamento | 8 GB eMMC |
| Tela | 7 polegadas, 1280×800 |
| Conectividade | Wi-Fi e Bluetooth |

## Decisão técnica importante

O NEXORA atual é um aplicativo Android (APK). Um sistema Linux puro não executa APKs Android diretamente. Portanto, a arquitetura ainda precisa ser investigada: podemos avaliar uma base Android mínima ou um Linux com uma camada de compatibilidade, mas não vamos assumir que esta última opção funcione neste hardware ARMv7.

A prioridade é encontrar a solução mais leve que realmente consiga executar o NEXORA e cumprir os objetivos acima.

## Segurança e recuperação

Nenhuma ROM será instalada antes de confirmar os arquivos corretos para o modelo SM-T280, documentar um caminho de recuperação e preservar os dados de identificação/calibração do dispositivo (incluindo EFS/NV, quando aplicável). Não serão feitas alterações para desativar proteções térmicas ou forçar frequências.

## Estado do projeto

- [x] Repositório criado.
- [x] Diagnóstico inicial do dispositivo coletado.
- [ ] Auditoria das opções de sistema e drivers.
- [ ] Escolha da arquitetura com base em testes de compatibilidade.
- [ ] Protótipo inicial.
- [ ] Testes de Wi-Fi, áudio, Bluetooth e transferência de arquivos.
- [ ] Integração e teste do NEXORA.
- [ ] Teste de comunicação LinkCable.

**Aviso:** ainda não existe uma ROM pronta para instalação. Este repositório documenta o planejamento e o desenvolvimento experimental.
