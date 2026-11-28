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
- [ ] Auditoria completa de licenças, blobs e scripts de build concluída (inventário inicial realizado; procedência/hash dos componentes necessários ainda pendente).
- [ ] Variante NEXORA ARMv7 compilada e validada (auditoria estática inicial realizada; sem build).
- [ ] Estratégia de imagem mínima e recuperação demonstrada (orçamento histórico de partições identificado; falta confirmar no dispositivo e reproduzir build).
- [ ] Testes de compatibilidade documentados com evidências reproduzíveis.

**Status: NÃO APROVADA AINDA.** Não iniciar Atividade 2 até fechar os itens pendentes ou registrar um bloqueio técnico com alternativa e evidência.


## 8. Auditoria aprofundada do port de referência (28/11/2026)

Arquivos consultados diretamente no repositório público do port:
- `results/FINAL-STATE.md`
- `results/phase-6/BUILD-V96-FINAL.md`
- `results/phase-2/partition-budget.md`
- `results/phase-2/blob-hal-inventory.md`
- `results/phase-2/source-inventory.md`
- `LICENSE`
- árvore Git completa, incluindo scripts de `sm-t280-phase6/scripts/`.

### 8.1 O que o tamanho da imagem realmente significa

O pacote Odin V96 é documentado com 1,6 GB; isso não é o mesmo que dizer que a partição system mede 1,6 GB nem prova que uma imagem reduzida caberá. O orçamento publicado para o dispositivo registra:
- boot: limite observado/configurado de 16 MiB; alvo máximo de engenharia 14,4 MiB;
- recovery: 16 MiB;
- system: 2.048 MiB; alvo inicial de engenharia 1.800 MiB;
- cache: 200 MiB;
- userdata: aproximadamente 5.044 MiB configurados (cerca de 4,8 GiB visíveis).

O próprio relatório diz que o tamanho real da imagem LineageOS 17.1 só é conhecido após build. A primeira compilação proposta pelo autor era ARM32, userdebug, sem GApps e com conjunto mínimo de apps. Não há proposta de redimensionar partições. Para o SM-T280-OS, esses números são referência histórica e ainda precisam ser conferidos contra o mapa de partições real do tablet em uso.

### 8.2 Blobs e licenças: risco importante

A licença MIT do repositório de referência cobre seus arquivos de software/documentação conforme os termos da licença; ela **não concede automaticamente direitos sobre firmware Samsung, blobs proprietários, bibliotecas Mali/Spreadtrum ou APKs de terceiros**.

O inventário do autor relata 113 arquivos vendor, dos quais 95 são ELF32 ARM. O relatório marca riscos críticos/altos para câmera, vídeo, Wi-Fi/Bluetooth, áudio e gráficos. Em particular:
- `libGLES_mali.so` não estava incluída no conjunto vendor listado;
- `gralloc.sc8830.so` também aparece comentada no manifesto de arquivos proprietários;
- os blobs de áudio e conectividade pertencem à geração Android 5.1 e exigem adaptação;
- a árvore de fontes de hardware Spreadtrum é parcial.

O relatório de origem também diz que o kernel exato AQJ1 não foi localizado naquele inventário; uma versão AQA4 foi usada apenas como aproximação. Os binários proprietários não têm licença de redistribuição clara no material auditado. Portanto, não copiar nem publicar blobs ou firmware no SM-T280-OS sem origem, hash e permissão devidamente verificados.

### 8.3 Resultado final e estado de câmera

O autor documenta que encerrou o port em 21/09/2026 por decisão própria. O relatório V96 lista a câmera HAL como funcional, mas o documento de estado final esclarece que a pré-visualização continua bloqueada por incompatibilidade de buffers no gralloc. Como a câmera do nosso tablet não é requisito, esse problema pode ser excluído do escopo funcional, sem esconder a limitação.

O mesmo relatório registra Mali-400 como GLES2 em hardware; GLES3 via SwiftShader/CPU não é uma solução de desempenho para jogos 3D pesados. Para o nosso objetivo (NEXORA, internet e arquivos), a prioridade é estabilidade e baixo consumo, não GLES3 emulado.

### 8.4 Auditoria inicial do NEXORA nativo

Arquivos consultados:
- `app/build.gradle.kts`
- `app/src/main/cpp/CMakeLists.txt`
- `app/src/main/cpp/native_bridge.cpp`

Confirmações:
- A ABI declarada no Gradle continua limitada a `arm64-v8a` e `x86_64`; portanto, o APK produzido com a configuração atual não atende ao ARMv7 do SM-T280.
- O CMake compila uma biblioteca JNI própria e inclui mGBA por `FetchContent`, fixado no commit `26b7884bc25a5933960f3cdcd98bac1ae14d42e2`, com C++17.
- O código JNI usa tipos de largura fixa e interfaces JNI usuais; a leitura estática do arquivo não prova compilação ou funcionamento em ARMv7.
- Ainda é necessário testar o build da revisão fixada do mGBA com o NDK configurado, verificar dependências opcionais/assembly/flags, inspecionar os ELF empacotados e testar o APK no Android 10 ARM32.
- Não alterar ABI de produção às cegas; fazer variante/branch e pipeline de CI isolados.

### 8.5 Conclusão desta rodada

A auditoria aprofundada confirma que o port de referência é uma base técnica útil, mas não um pacote pronto para adoção. As maiores lacunas para nossa reprodução são: obter e verificar a árvore exata de device/kernel/hardware usada na versão final; inventariar procedência/licença e hashes dos blobs necessários; confirmar o layout real de partições; e compilar/validar NEXORA ARMv7.

A estratégia mais segura continua sendo uma primeira imagem Android 10 ARM32 mínima, sem GApps e sem blobs redistribuídos sem autorização, com interface SM-T280-OS própria. Nenhum binário de terceiros foi copiado, nenhum build foi executado e nenhuma partição foi gravada nesta rodada.


### 8.6 Reprodutibilidade real dos scripts

O script `build-v96-final.sh` foi inspecionado. Ele não é um compilador autossuficiente nem um pacote que possa ser executado isoladamente: espera uma árvore LineageOS 17.1 previamente preparada em `/home/lineage/android/lineage-17.1`, device tree em `device/samsung/gtexswifi`, scripts auxiliares e arquivos de entrada adicionais. Ele aplica uma sequência de patches V87–V99, compila vários alvos Android, gera `systemimage`, converte a imagem para o formato legacy sparse e empacota para Odin.

O patch V99, por exemplo, exige previamente `GmsCore.apk`, `FakeStore.apk`, `Android.mk` e `microg-permissions.xml` numa pasta local do device tree. Esses APKs não são fornecidos pelo script. Isso reforça que clonar apenas o repositório público não basta para reproduzir o build V96.

Para nosso projeto, a reprodução deve começar com inventário dos inputs e fontes exatas, sem executar os scripts cegamente. Precisamos reconstruir um ambiente limpo e fixar manifest/commits, ferramentas e hashes; depois executar patches em árvore descartável e validar os resultados antes de qualquer empacotamento.


## 9. Pesquisa complementar e revisão das premissas (28/11/2026)

### 9.1 Estado real do port Android 10

A leitura direta de `results/FINAL-STATE.md` e `results/phase-6/BUILD-V96-FINAL.md` refinou a avaliação:
- O autor registra Android 10 estável no hardware e um ciclo de aproximadamente 99 iterações.
- A versão final V96 foi compilada em 21/09/2026, com validações estáticas `V96_STATIC_VERIFY_PASS` e `V96_BUILD_AND_PACKAGE_PASS`; o pacote documentado tem SHA-256 publicado e tamanho de 1,6 GB.
- O estado final relata boot, tela/toque, Wi-Fi e Bluetooth coexistentes, botão Power/suspensão, armazenamento, microfone e decodificação H.264 por hardware.
- O preview da câmera continuou sem funcionar por falha de alocação de buffers no gralloc. A câmera não é requisito do SM-T280-OS e pode ficar fora do escopo.
- A GPU Mali-400 é GLES 2.0 em hardware. A compatibilidade GLES 3 por SwiftShader/CPU não é apropriada como caminho de desempenho para jogos 3D pesados.
- O repositório de referência não fornece as imagens, APKs, blobs ou árvore completa de fontes no Git; mantém scripts e documentação.

A interrupção do projeto de referência foi uma decisão do autor, não evidência de que o tablet não possa executar Android 10. O resultado alcançado é útil, mas ainda precisa de reprodução independente para ser adotado.

### 9.2 Orçamento de partições: o que sabemos e o que não sabemos

O relatório histórico de orçamento lista:
- boot: 16 MiB (alvo de engenharia até 14,4 MiB);
- recovery: 16 MiB;
- system: 2.048 MiB (alvo inicial de engenharia até 1.800 MiB);
- cache: 200 MiB;
- userdata: aproximadamente 5.044 MiB configurados / 4,8 GiB visíveis.

O mesmo relatório diz expressamente que o tamanho real de uma compilação LineageOS 17.1 só pode ser conhecido após o build. Portanto:
- 1,6 GB é o tamanho do pacote Odin V96, não uma medição isolada da partição system;
- os números de partição são observados/configurados no ambiente de referência, não confirmados na instalação atual do usuário;
- não redimensionar partições nem assumir que o layout atual é idêntico ao de referência;
- a primeira imagem experimental deve ser ARM32, userdebug, sem GApps, com o mínimo de aplicações e sem novas partições.

### 9.3 Inventário de blobs e fontes: pendências críticas

O inventário publicado para o port lista 113 arquivos vendor, sendo 95 ELF32 ARM. Ele classifica riscos como críticos/altos em câmera, vídeo, gráficos, áudio e conectividade. Em especial, o manifesto comenta como ausentes `libGLES_mali.so` e `gralloc.sc8830.so`; a fonte de device/kernel/hardware é parcial e o kernel exato AQJ1 não foi localizado no inventário. AQA4 aparece apenas como aproximação histórica.

Consequência: o MIT do repositório de scripts não autoriza redistribuir automaticamente blobs proprietários. O nosso processo deve extrair apenas de firmware obtido legalmente para o modelo, registrar versão e SHA-256 localmente, verificar compatibilidade e manter blobs fora do repositório público quando não houver licença de redistribuição. Não publicar firmware, chaves, dados de usuário ou dumps integrais.

### 9.4 NEXORA: avaliação estática mais específica

Na revisão atual de `Cartago137/NEXORA`:
- Gradle: `minSdk=26`, `targetSdk=36`, NDK `27.2.12479018`, ABI filters somente `arm64-v8a` e `x86_64`.
- CMake: C++17; baixa mGBA por FetchContent com commit fixo `26b7884bc25a5933960f3cdcd98bac1ae14d42e2`; cria `nexora_native` e liga contra `mgba` e `log`.
- JNI usa APIs Android padrão e tipos de largura fixa, mas isso não substitui um build e teste ARM32.
- O Android NDK/CMake suporta oficialmente `armeabi-v7a`. A configuração da ABI precisa ser feita em build isolado; cada ABI usa seu próprio diretório de build.
- Riscos a verificar: opções de compilação e assembly do mGBA, dependências transitivas, alinhamento/NEON, símbolos ELF, carregamento JNI, memória e desempenho no Cortex-A7. A simples inclusão do filtro ABI não é prova.

Plano correto: criar branch ou variante experimental ARMv7 no NEXORA; compilar no CI com diretório CMake limpo; inspecionar todas as bibliotecas nativas dentro do APK (ELF32 ARM EABI5); instalar em Android ARM32 API 29; executar inicialização do app, carregar ROM de teste legal, input, áudio e save/load. Não substituir o APK principal até todos os testes passarem.

### 9.5 Fontes adicionais de hardware

Foram identificadas árvores comunitárias antigas para `gtexswifi` (device tree, kernel, hardware Spreadtrum e vendor), incluindo repositórios arquivados da organização `gtexswifi`. Elas ajudam a mapear os componentes, mas são bases CM/Lineage 14.1 parciais e não equivalem à árvore exata final do port Android 10. Não usar a configuração LTE/SM-T285 como se fosse a versão Wi-Fi SM-T280.

### 9.6 Resultado desta rodada de pesquisa

A pesquisa fortalece a escolha de prototipar sobre Android 10 ARM32 específico do SM-T280, mas não autoriza ainda iniciar a construção do núcleo. Antes precisamos:
1. Fixar os commits/manifestos exatos da árvore Android 10 de referência e mapear os inputs que não estão versionados.
2. Definir procedência, hash e política de uso dos blobs necessários.
3. Confirmar o mapa de partições do tablet atual sem modificar nada.
4. Criar e compilar uma variante ARMv7 real do NEXORA em branch isolada.
5. Planejar a imagem mínima e uma recuperação comprovada com firmware stock correspondente.

**Estado da Atividade 1 permanece EM ANDAMENTO.** Esta rodada foi pesquisa e auditoria documental/estática; não houve compilação, emulação, instalação ou teste físico.


### 9.7 Caminho de recuperação: firmware de fábrica candidato identificado

O histórico do tablet registra bootloader `T280XXU0AQJ1`. A pesquisa encontrou listagens públicas do firmware SM-T280 / Brasil ZTO / Android 5.1.1 com AP `T280XXU0AQJ1` e CSC `T280ZTO0AQJ1`; o repositório de referência também documenta que manteve um conjunto stock AQJ1 para restauração. Isso é uma pista concreta de recuperação, não uma confirmação de que os arquivos locais correspondem ao CSC/serial/estado exato do tablet.

Antes de considerar qualquer procedimento:
- confirmar a identidade completa do firmware/CSC do tablet;
- obter o pacote de fonte confiável e conferir SHA-256 contra mais de uma fonte confiável;
- verificar assinaturas/estrutura e integridade dos componentes BL/AP/CSC;
- garantir backup de dados e partições críticas, incluindo EFS/NV, sem publicar esses dados;
- confirmar que Download Mode e Odin reconhecem o dispositivo e que o procedimento de recuperação é específico do SM-T280;
- não usar PIT, não marcar Re-Partition e não gravar nada durante a Atividade 1.

A restauração stock é apenas plano de contingência a ser demonstrado em documentação. Nenhum firmware foi baixado, validado ou aplicado nesta rodada.

Fontes públicas consultadas: catálogo do firmware SM-T280 ZTO AQJ1 e registro do projeto de referência que documenta o stock AQJ1.


## 10. Execução prática iniciada: NEXORA ARMv7 isolado (28/11/2026)

A auditoria deixou claro que o bloqueio de ABI precisa ser resolvido no aplicativo, não por uma alteração no sistema operacional. Para transformar a hipótese em um teste reproduzível, foi criada uma implementação experimental no repositório NEXORA:

- Branch isolada: https://github.com/Cartago137/NEXORA/tree/experiment/sm-t280-armv7
- Pull request em rascunho: https://github.com/Cartago137/NEXORA/pull/36
- Workflow dedicado: `.github/workflows/sm-t280-armv7.yml`
- Configuração experimental: inclui `armeabi-v7a` sem alterar a branch `main`.
- Critério automatizado: compilar o APK e verificar a presença de `lib/armeabi-v7a/libnexora_native.so` e `lib/armeabi-v7a/libmgba.so`.
- Documento de critérios no NEXORA: `docs/SM-T280-ARMV7-EXPERIMENT.md`.

O PR foi aberto como draft deliberadamente: não deve ser integrado à versão principal antes dos testes. A validação automatizada ainda precisa produzir um resultado de execução; a criação do workflow e do PR, por si só, não prova que o build passou.

### 10.1 Portões de validação ARMv7

1. CI compila Gradle, CMake, JNI e mGBA para `armeabi-v7a`.
2. APK contém as duas bibliotecas nativas esperadas.
3. Inspeção ELF confirma ARM 32-bit e dependências compatíveis.
4. APK instala e inicia em Android 10 ARM32.
5. NEXORA carrega ROM de teste legal e passa testes de input, áudio e save/load no hardware.

**Estado:** implementação experimental preparada; CI e validação de runtime ainda pendentes. A ABI principal do NEXORA permanece inalterada. Nenhum APK ARMv7 foi declarado funcional, nenhum build foi confirmado como aprovado e o tablet não foi modificado.


### 10.2 Primeira execução de CI: falhas de ambiente identificadas e corrigidas

A primeira execução do workflow ARMv7 falhou antes de iniciar Gradle/CMake. Os logs mostram dois problemas de configuração do runner, não erros do código nativo:

1. A ação de configuração do Android SDK tentou instalar o pacote legado `tools`, que não está mais disponível. A configuração foi corrigida para solicitar apenas `platform-tools`.
2. A instalação seguinte falhou porque o repositório de SDK do runner não encontrou `platforms;android-37`. A branch experimental foi ajustada para compilar com SDK Android 36 / Build Tools 36.0.0, mantendo `targetSdk=36`. Essa mudança é isolada na branch de experimento; a branch principal não foi alterada.

A execução inicial foi interrompida na preparação do SDK, antes de qualquer compilação de C/C++ ou inspeção do APK. Portanto, ainda não existe resultado sobre a compatibilidade ARMv7 do mGBA/JNI. A próxima execução precisa confirmar que o ambiente passa dessa etapa e chega ao build nativo.
