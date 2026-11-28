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
| Dispositivo | Samsung Galaxy Tab A 7.0 — SM-T280 (gtexswifi) |
| Processador | Spreadtrum SC7730SW / SC8830, 4× Cortex-A7 |
| Arquitetura | ARMv7, 32 bits |
| GPU | Mali-400MP2, GLES 2.0 em hardware |
| Memória RAM | Aproximadamente 1,5 GB |
| Armazenamento | 8 GB eMMC |
| Tela | 7 polegadas, 1280×800 |
| Conectividade | Wi-Fi e Bluetooth |

## Arquitetura em investigação

Foi encontrado um port documentado de LineageOS 17.1 / Android 10 para o modelo exato SM-T280, com evidências de boot, Wi-Fi, Bluetooth, áudio e tela funcionais em hardware. A alternativa Linux com compatibilidade Android foi comparada e apresenta riscos maiores para ARMv7 e kernel 3.10.

A arquitetura candidata é uma base Android 10 32-bit específica do tablet, reduzida e com interface própria do SM-T280-OS. Isso ainda não é uma ROM pronta nem autorização para instalação.

**Bloqueio identificado:** o NEXORA atual exige Android 8 ou superior, mas suas bibliotecas nativas são compiladas somente para ARM64 e x86_64. O SM-T280 é ARMv7 32-bit. Será necessária uma variante `armeabi-v7a` do NEXORA, validada com JNI/mGBA.

Consulte [Auditoria técnica da Atividade 1](docs/ACTIVITY-1-TECHNICAL-AUDIT.md) e [Arquitetura](docs/ARCHITECTURE.md).

## Segurança e recuperação

Nenhuma ROM será instalada antes de confirmar os arquivos corretos para o modelo SM-T280, documentar um caminho de recuperação e preservar os dados de identificação/calibração do dispositivo (incluindo EFS/NV, quando aplicável). Não serão feitas alterações para desativar proteções térmicas ou forçar frequências.

## Estado do projeto

- [x] Repositório criado.
- [x] Diagnóstico inicial do dispositivo coletado.
- [x] Auditoria inicial das alternativas Android e Linux.
- [x] Port Android 10 específico do SM-T280 localizado e documentado.
- [x] Incompatibilidade ABI atual do NEXORA identificada.
- [ ] Auditoria completa de kernel, blobs, scripts e licenças.
- [ ] Variante NEXORA ARMv7 compilada e validada.
- [ ] Estratégia de imagem mínima e recuperação demonstrada.
- [ ] Atividade 1 aprovada.
- [ ] Protótipo inicial.
- [ ] Testes físicos de Wi-Fi, áudio, Bluetooth e transferência de arquivos.

**Aviso:** ainda não existe uma ROM pronta para instalação neste repositório. Builds de terceiros não foram instalados nem validados por este projeto.
