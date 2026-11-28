# Atividade 1 — Auditoria técnica e arquitetura (27/11/2026)

## Estado

**Em andamento — arquitetura candidata identificada; validação de compatibilidade do NEXORA ainda bloqueia o encerramento da atividade.**

Esta auditoria foi feita sem gravar partições nem alterar o tablet físico.

## 1. Hardware e estado de partida

Dados já registrados no projeto:
- Samsung Galaxy Tab A 7.0 Wi-Fi, modelo SM-T280 (codinome `gtexswifi`).
- SoC Spreadtrum SC7730SW / família SC8830; 4× ARM Cortex-A7, ARMv7 32-bit.
- GPU Mali-400MP2, capacidade de hardware GLES 2.0.
- RAM aproximada: 1,5 GB; eMMC de 8 GB; tela 800×1280.
- Instalação observada no dispositivo: LineageOS 14.1 / Android 7.1.2, kernel 3.10.65.
- Histórico relatado: Wi-Fi funciona; áudio não funciona nesta instalação; Bluetooth pareia, mas transferência ainda não foi validada.

A câmera está defeituosa e não é requisito principal.

## 2. Evidência específica do SM-T280

Foi localizado e auditado o projeto público:
https://github.com/YIRMELSANCHEZ/porting-galaxy-tab-a

O repositório documenta um port de LineageOS 17.1 / Android 10 para o SM-T280, com scripts, relatórios e uma cadeia de aproximadamente 99 iterações.

Resultados declarados e documentados pelo autor:
- Android 10 inicializa no hardware e chega ao launcher.
- Tela, toque, rotação e botão Power funcionam após correções.
- Wi-Fi 2,4 GHz e Bluetooth coexistem no chip Marlin/SC2331.
- Áudio funcional.
- Armazenamento e microfone funcionais.
- Mali-400 funciona com aceleração de hardware GLES 2.0.
- H.264 por hardware foi habilitado com limitações nos codecs proprietários antigos.
- Um aplicativo de teste inicia e pode ser utilizado.

Limitações registradas:
- O Mali-400 oferece GLES 2.0 em hardware. GLES 3.0 é obtido por SwiftShader/CPU e tem desempenho de poucos FPS em cargas 3D exigentes.
- Há uma limitação de preview de câmera/gralloc no Android 10.
- O autor encerrou a migração em 2026-09-21 por decisão própria, devido ao teto de desempenho e à questão de câmera.

Referências técnicas diretas:
- Estado final: https://github.com/YIRMELSANCHEZ/porting-galaxy-tab-a/blob/main/results/FINAL-STATE.md
- Build V96: https://github.com/YIRMELSANCHEZ/porting-galaxy-tab-a/blob/main/results/phase-6/BUILD-V96-FINAL.md
- Diagnóstico gráfico: https://github.com/YIRMELSANCHEZ/porting-galaxy-tab-a/blob/main/results/phase-6/G1-FINDINGS.md
- Bluetooth: https://github.com/YIRMELSANCHEZ/porting-galaxy-tab-a/blob/main/results/phase-6/BLUETOOTH-FINDINGS.md
- Plano da fase de inicialização: https://github.com/YIRMELSANCHEZ/porting-galaxy-tab-a/blob/main/results/phase-6/PHASE6-PLAN.md

**Importante:** os resultados acima pertencem ao projeto de referência, não a uma ROM compilada ou testada por este repositório. O pacote V96 é documentado como build de 1,6 GB, mas os binários grandes foram excluídos do Git. Não copiar nem instalar pacotes de terceiros sem auditar origem, hashes, licença, partições e recuperação.

## 3. Auditoria do NEXORA (bloqueio concreto)

Repositório auditado: https://github.com/Cartago137/NEXORA

Arquivo atual: `app/build.gradle.kts`
- `minSdk = 26` (Android 8.0).
- `targetSdk = 36`.
- `compileSdk = 37`.
- `abiFilters = ["arm64-v8a", "x86_64"]`.
- Projeto contém código nativo C/C++ via CMake/NDK.

Consequências:
1. Android 10 (API 29) satisfaz o `minSdk 26`; a versão-alvo 36 exige testes de comportamento, mas não é por si só uma barreira de instalação.
2. O SM-T280 é ARMv7 de 32 bits. A configuração atual do NEXORA não gera `armeabi-v7a`.
3. Portanto, **o APK atual não é compatível com o SM-T280**, mesmo que o sistema Android 10 inicialize.
4. O projeto NEXORA deve produzir uma variante `armeabi-v7a`, incluindo todas as dependências nativas (especialmente mGBA/JNI), e validar instalação e execução real no Android 10/ARMv7.
5. Não basta adicionar `armeabi-v7a` ao filtro: é necessário confirmar que o código C/C++, toolchain, bibliotecas e dependências compilam e funcionam em ARMv7. O APK resultante deve ser inspecionado (ABI ELF, bibliotecas empacotadas) e instalado em hardware ARMv7.

Este é um bloqueio entre projetos, não algo que possa ser corrigido apenas na ROM. Foi aberto o acompanhamento técnico [NEXORA #35](https://github.com/Cartago137/NEXORA/issues/35) com critérios de aceitação para ARMv7.

## 4. Comparação de arquiteturas

### Opção A — Android mínimo baseado no port específico do SM-T280

**Pontos fortes**
- Existe uma implementação Android 10 específica para o exato modelo.
- Os componentes difíceis (boot, display, touchscreen, Wi-Fi, Bluetooth, áudio e integração Spreadtrum) já foram levados a um estado funcional em hardware por outro projeto.
- Android 10/API 29 satisfaz o minSdk atual do NEXORA.
- APK Android pode executar nativamente, sem virtualização.

**Pontos fracos**
- Continua sendo uma base Android, mesmo com interface e serviços próprios.
- Mali-400 limita gráficos a GLES 2.0 em hardware.
- Requer auditoria de blobs, scripts, licenças e reprodução de build.
- O pacote de referência não é uma ROM pronta aprovada para este dispositivo/instalação.

### Opção B — Linux puro com camada Android

Candidatos pesquisados: Waydroid/Anbox e postmarketOS.

**Pontos fortes**
- Maior liberdade para construir uma interface e serviços Linux próprios.
- Possibilidade conceitual de executar Android em container, compartilhando kernel.

**Bloqueios/riscos**
- Waydroid atual documenta suporte de CPU x86_64 e ARM64; o SM-T280 é ARMv7 32-bit.
- Waydroid exige Linux com Binder e ashmem ou memfd; o kernel legado 3.10 do dispositivo não deve ser presumido compatível com o conjunto exigido pela versão atual.
- Wayland, aceleração gráfica e integração do hardware Spreadtrum precisariam ser portados.
- Não foi encontrada evidência de uma implementação Waydroid funcional no SM-T280.
- Anbox/soluções antigas também exigiriam integração de kernel e gráficos não demonstrada para este dispositivo.

Conclusão: não é uma base demonstrada e apresenta risco muito maior que o port Android 10 já existente.

### Opção C — Linux puro sem camada Android

Pode ser mais simples para rede e transferência, mas não executa APK Android diretamente. Falha no requisito obrigatório de executar o NEXORA localmente. Não é arquitetura final aceitável.

## 5. Arquitetura candidata

**Candidata recomendada para prototipagem: base Android 10 32-bit específica do SM-T280, profundamente enxugada, com interface própria do SM-T280-OS.**

A distinção do produto será feita na experiência e na composição do sistema: launcher próprio, conjunto mínimo de serviços, fluxo de arquivos e ferramentas de teste. Não será simplesmente instalar uma ROM genérica e chamar isso de sistema novo.

Essa escolha é uma decisão técnica provisória, não aprovação para flash. Antes de fechar a Atividade 1, ainda precisamos:
- auditar a árvore de dispositivo, kernel, vendor blobs, scripts e licenças do port de referência;
- confirmar a configuração 32-bit do userspace Android 10 e os limites de armazenamento/partições;
- obter um APK NEXORA ARMv7 real e provar instalação/execução no Android 10 (ou construir uma prova reproduzível equivalente);
- definir como gerar uma imagem menor e recuperável;
- verificar o estado de recuperação/firmware original do tablet sem executar gravação.

## 6. Plano de validação sem risco ao tablet

1. Auditoria estática dos arquivos e scripts de build do port de referência.
2. Auditoria de compatibilidade NEXORA: `armeabi-v7a`, API mínima, bibliotecas JNI e renderização GLES.
3. Reproduzir build em ambiente de compilação isolado, se houver ambiente e recursos disponíveis.
4. Validar imagem e conteúdo sem gravar no dispositivo.
5. Preparar plano de recuperação específico para SM-T280 e verificar integridade dos arquivos.
6. Só considerar teste físico após existir pacote verificado, backup e procedimento de recuperação; qualquer flash exige autorização explícita do usuário.

## 7. Critérios de saída da Atividade 1

- [x] Hardware e codinome identificados.
- [x] Alternativa Android específica para o modelo localizada.
- [x] Evidência documentada de Wi-Fi, Bluetooth, áudio, display e boot em Android 10.
- [x] Linux com camada Android comparado e riscos identificados.
- [x] Incompatibilidade atual do NEXORA (ABI) identificada.
- [ ] Auditoria de licenças, blobs e scripts de build concluída.
- [ ] Variante NEXORA ARMv7 validada.
- [ ] Estratégia de imagem mínima e recuperação demonstrada.
- [ ] Testes de compatibilidade documentados com evidências reproduzíveis.

**Status: NÃO APROVADA AINDA.** Não iniciar Atividade 2 até fechar os itens pendentes ou registrar um bloqueio técnico com alternativa e evidência.
