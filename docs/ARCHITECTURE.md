# Arquitetura — SM-T280-OS

## 1. Missão

Construir um ambiente operacional experimental, extremamente leve, para o Galaxy Tab A 7.0 SM-T280. O uso principal será servir como estação de testes do NEXORA, com internet, execução local do aplicativo, transferência de arquivos e testes de comunicação com outro dispositivo.

A interface, os serviços e a experiência do SM-T280-OS serão próprios. A base técnica, porém, precisa executar o APK real do NEXORA sem emulação pesada.

## 2. Restrições do hardware

- Dispositivo: Samsung Galaxy Tab A 7.0 Wi-Fi (SM-T280, codinome `gtexswifi`).
- SoC Spreadtrum SC7730SW / família SC8830.
- Quatro núcleos Cortex-A7, ARMv7 de 32 bits.
- GPU Mali-400MP2, GLES 2.0 em hardware.
- Cerca de 1,5 GB de RAM e 8 GB eMMC.
- Tela 800×1280.
- Kernel observado na instalação atual: Linux 3.10.65.
- Instalação observada: LineageOS 14.1 / Android 7.1.2.
- Wi-Fi funciona na instalação atual; áudio apresenta falha; Bluetooth pareia, mas transferência ainda não foi validada.

## 3. Evidência nova: port Android 10 para o modelo exato

Foi localizado o projeto https://github.com/YIRMELSANCHEZ/porting-galaxy-tab-a, que documenta cerca de 99 iterações de LineageOS 17.1 / Android 10 no SM-T280.

O projeto de referência relata boot ao launcher, tela e toque, Wi-Fi, Bluetooth coexistente, áudio, armazenamento e aceleração Mali-400 GLES2 funcionais em hardware. Também documenta limites de desempenho da GPU e uma falha específica de preview de câmera/gralloc. A migração foi encerrada pelo autor em 2026-09-21.

Isso é evidência muito mais forte que uma hipótese genérica de compatibilidade, mas não prova que o SM-T280-OS já possui uma ROM funcional. O código, scripts, blobs, licenças, partições e método de recuperação ainda precisam ser auditados antes de qualquer reutilização ou build.

Relatório detalhado: [Auditoria técnica da Atividade 1](ACTIVITY-1-TECHNICAL-AUDIT.md).

## 4. Requisito que determina a arquitetura: NEXORA

A configuração atual auditada em `Cartago137/NEXORA/app/build.gradle.kts` informa:
- `minSdk = 26` (Android 8).
- `targetSdk = 36`.
- ABI nativas: `arm64-v8a` e `x86_64` somente.
- Dependência de código nativo C/C++ via CMake/NDK.

Android 10/API 29 satisfaz o nível mínimo do aplicativo, mas o SM-T280 é ARMv7 32-bit. O APK atual não contém ABI compatível com o tablet. A integração exige uma variante NEXORA `armeabi-v7a`, incluindo JNI e mGBA, seguida de inspeção do APK e teste real.

Esse bloqueio precisa ser resolvido no projeto NEXORA e não pode ser corrigido apenas pelo sistema operacional.

## 5. Comparação dos caminhos

### A. Android 10 mínimo e específico do SM-T280

É a candidata mais forte para prototipagem porque já existe evidência de boot e dos principais drivers no modelo exato. Permite executar APKs Android nativamente, sem container ou máquina virtual.

Limitações: continua usando Android como base; Mali-400 é GLES2 em hardware; exige auditoria/reprodução do port e redução cuidadosa do sistema.

### B. Linux mínimo com camada de compatibilidade Android

Waydroid é baseado em container Android e depende de Binder e ashmem ou memfd. A documentação atual lista x86_64 e ARM64, enquanto o SM-T280 é ARMv7 32-bit. O kernel 3.10, a sessão gráfica Wayland, os drivers Spreadtrum e a GPU exigiriam trabalho de port não demonstrado neste dispositivo.

Não há evidência localizada de Waydroid funcional no SM-T280. Esta opção permanece experimental de alto risco.

### C. Linux puro sem compatibilidade Android

Pode atender rede e transferência, mas não executa APK diretamente e falha no requisito de executar o NEXORA localmente. Não é solução final aceitável sem uma mudança de requisito.

## 6. Candidata atual

**Base Android 10 32-bit específica do SM-T280, reduzida ao mínimo necessário, com interface própria e serviços essenciais do SM-T280-OS.**

A identidade de sistema próprio será construída na interface, inicialização, seleção de serviços e ferramentas, não pela troca de nome de uma ROM genérica.

Esta é uma arquitetura candidata para prototipagem, ainda não uma autorização de instalação nem aprovação final da Atividade 1.

## 7. Pendências antes de fechar a Atividade 1

1. Auditar árvore de dispositivo, kernel, vendor blobs, scripts e licenças do port de referência.
2. Confirmar userspace 32-bit, partições, armazenamento e dependências da imagem.
3. Construir e validar uma variante NEXORA ARMv7; testar instalação/execução no Android 10.
4. Definir estratégia de imagem mínima, compilação reproduzível e recuperação.
5. Preparar plano de recuperação específico do SM-T280 sem gravar partições.
6. Documentar evidências e bloqueios.

**Não iniciar a Atividade 2 enquanto estes critérios não forem atendidos ou enquanto um bloqueio técnico não estiver precisamente documentado.**

## 8. Segurança

- Não gravar partições sem confirmar modelo, imagens, hashes, backup e recuperação.
- Não presumir que um pacote de terceiros é seguro ou instalável.
- Não alterar BL, CP, PIT, EFS/NV nem partições de dados sem justificativa e autorização explícita.
- Não desativar proteções térmicas nem forçar clocks/tensões.
- Distinguir código, build, imagem validada em ambiente de teste e ROM testada fisicamente.
