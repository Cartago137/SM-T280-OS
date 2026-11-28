# Arquitetura — SM-T280-OS

## 1. Missão

Construir um ambiente operacional experimental, extremamente leve, para o Galaxy Tab A 7.0 SM-T280. O uso principal será servir como estação de testes do NEXORA, com internet, execução local do aplicativo, transferência de arquivos e testes de comunicação com outro dispositivo.

A preferência do projeto é explorar uma solução nova e enxuta, sem escolher Android por conveniência. A decisão final, porém, precisa respeitar o requisito de executar o NEXORA real no tablet.

## 2. Restrições do hardware

- SoC Spreadtrum SC7730SW.
- Quatro núcleos Cortex-A7, ARMv7 de 32 bits.
- GPU Mali-400.
- Cerca de 1,5 GB de RAM.
- Armazenamento eMMC de 8 GB.
- Kernel atualmente observado: Linux 3.10.65.
- Dispositivo Wi-Fi only.

O hardware é antigo e tem recursos limitados. Compatibilidade de drivers, aceleração gráfica, consumo de memória e estabilidade são critérios centrais.

## 3. Requisito que determina a arquitetura

O NEXORA atual é distribuído como APK Android. Linux convencional não executa APK diretamente. Uma arquitetura Linux independente só atende ao objetivo se houver uma camada Android compatível e funcional para ARMv7 — algo que precisa ser demonstrado, não presumido.

## 4. Caminhos a investigar

### A. Base Android mínima

Investigar uma base Android compatível com o SM-T280, removendo serviços e componentes desnecessários. É o caminho mais direto para executar o APK, mas não corresponde plenamente ao desejo de um sistema não Android.

### B. Linux mínimo com compatibilidade Android

Investigar um Linux enxuto e a possibilidade real de executar aplicações Android ARMv7. É o caminho mais alinhado à ideia de um sistema independente, mas tem risco técnico elevado: compatibilidade de Binder, gráficos, áudio, rede e runtime pode inviabilizar a solução.

### C. Linux mínimo sem executar APK localmente

Pode servir como ambiente de transferência e testes de rede, mas não cumpre o requisito central de instalar e executar o NEXORA. Não deve ser considerado solução final.

## 5. Critérios para escolher

1. Executar o NEXORA no próprio tablet.
2. Wi-Fi estável e acesso à internet.
3. Transferir arquivos de/para celular e computador.
4. Permitir testes de LinkCable.
5. Consumir pouca RAM e armazenamento.
6. Manter interface simples e inicialização rápida.
7. Ter método de recuperação confiável.

## 6. Diagnóstico já conhecido

O tablet está atualmente com LineageOS 14.1 / Android 7.1.2 e kernel 3.10.65. Wi-Fi funciona. O áudio não funciona corretamente nesta instalação, embora os dispositivos de saída apareçam reconhecidos. Bluetooth pareia, mas transferência clássica de arquivos ainda não foi validada. A câmera está defeituosa e não é prioridade.

Foi coletado um relatório ADB inicial com informações de CPU, memória, armazenamento, GPU, serviços térmicos e sistema. Não repetir coleta sem uma pergunta técnica concreta que dependa dela.

## 7. Regras de segurança

- Não instalar ou gravar uma imagem sem confirmar que é destinada exatamente ao SM-T280.
- Identificar firmware original e método de recuperação antes de qualquer flash.
- Planejar e preservar backup de EFS/NV e dados relevantes, quando aplicável.
- Não desativar proteções térmicas nem forçar clocks ou tensão.
- Não tratar builds de outros modelos como compatíveis.
- Distinguir claramente código-fonte, protótipo compilável, imagem testada e ROM pronta para instalação.

## 8. Próximas etapas

1. Auditar repositórios, árvores de dispositivo, kernels e firmwares específicos do SM-T280.
2. Verificar o estado e a compatibilidade dos drivers essenciais: Wi-Fi, Bluetooth, áudio, display e GPU.
3. Comparar as opções A e B com evidências concretas.
4. Definir um protótipo que possa ser testado sem arriscar o tablet.
5. Só então planejar compilação, recuperação e instalação.
